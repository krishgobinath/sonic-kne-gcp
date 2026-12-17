# sonicvs2-kne — what is installed and what min-5clos needs

Host: `gobinath@136.119.80.104` (`sonicvs2-kne`, zone `us-central1-f`, project `scaleup-devel`).

SSH:

```bash
ssh -i ~/.ssh/google_compute_engine gobinath@136.119.80.104
```

Export tools on non-login shells:

```bash
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
```

---

## 1. GCP VM (already provisioned)

| Item | Value |
|---|---|
| Name | `sonicvs2-kne` |
| External IP | `136.119.80.104` |
| Internal IP | `10.128.0.26` |
| Machine | `n2-standard-32`, nested virtualization (`/dev/kvm`, `vmx`) |
| Disk | ~512 GB boot |
| OS / kernel | Ubuntu, `7.0.0-1021-gcp` |

Nested virt is required: each switch pod runs QEMU/KVM with a SONiC qcow2.

---

## 2. Host packages and kernel (installed on this VM)

### Packages

```text
docker.io          29.1.3
qemu-utils         (qemu-nbd for switch identity / disk prep)
sshpass
python3 / python3-venv
git, wget, curl
make, gcc, build-essential, libpcap-dev
```

User groups: `docker`, `kvm`.

### Kernel modules / sysctls

| Setting | Why |
|---|---|
| `nbd` (`max_part=8`), `/dev/nbd0` | Switch container attaches qcow2 via qemu-nbd |
| `br_netfilter` + `bridge-nf-call-iptables=1` | Cluster DNS / kube-proxy NAT on the kind bridge |
| `fs.inotify.max_user_instances=1280` | Many pods / watches |
| `fs.inotify.max_user_watches=655360` | Same |
| `net.core.somaxconn=4096` | Connection backlog |

Also applied inside the kind node after create:

```bash
sudo docker exec kne-control-plane modprobe nbd max_part=8
sudo docker exec kne-control-plane sysctl -w net.bridge.bridge-nf-call-iptables=1
```

---

## 3. Host CLIs (installed on this VM)

| Tool | Version / location |
|---|---|
| Go | `1.25.4` → `/usr/local/go/bin/go` |
| kubectl | `v1.38.0` → `/usr/local/bin/kubectl` |
| kind | `v0.27.0` → `~/go/bin/kind` |
| kne | `openconfig/kne` @ `68d11a4` → `/usr/local/bin/kne`, sources in `~/kne` |

---

## 4. Kind / KNE cluster (installed; no topology until create)

Single-node kind cluster named `kne`:

| Item | Value |
|---|---|
| Node | `kne-control-plane` (`kindest/node:v1.26.0`) |
| Kind config | `~/kne/kind/kind-no-cni.yaml` (`max-pods: 512`, mounts `/tmp/kne`, `/data/kne-pv`) |
| Deploy | `kne deploy ~/kne/cmd/deploy/testdata/kind-deployment.yaml` |

### What runs in the cluster (platform only)

| Namespace | Components |
|---|---|
| `kube-system` | etcd, apiserver, controller-manager, scheduler, CoreDNS ×2, kindnet, kube-proxy |
| `meshnet` | meshnet DaemonSet (topology veth cabling) |
| `metallb-system` | controller + speaker — pool `172.18.0.50–172.18.0.150` |
| `local-path-storage` | local-path-provisioner |
| `ixiatg-op-system` | IxiaTG / KENG operator |
| `arista-ceoslab-operator-system` | cEOS operator (unused by this topo) |
| `srlinux-controller` | SR Linux controller (unused) |
| `lemming-operator` | Lemming controller (unused) |

There are **no worker nodes**. Everything schedules on `kne-control-plane`.

---

## 5. What min-5clos-otg needs beyond the empty cluster

Topology file: `min-5clos-kne/min-5clos-otg.pb.txt`  
Namespace: `30`  
Nodes: 10× `HOST` (`supersonic-vs:latest`) + 1× `KEYSIGHT` `otg` (4 ports).

### On the GCP host (extra vs empty kne deploy)

| Requirement | Purpose |
|---|---|
| Local Docker registry `:5000` | Reliable way to get images into kind (`kind load` is flaky here) |
| Image `supersonic-vs:latest` on host **and** in kind containerd | SONiC VS pods (`/startup.sh`, `SWITCH_ID` / `TOPO_ID` / `MGMT_PREFIX`) |
| `nbd` loaded in kind node | Switch disk prep at pod start |
| Enough CPU/RAM/disk | 10 QEMU switches + Ixia-c; `n2-standard-32` / 512G is the size used |
| Optional: `caspian-kne` helpers | `fix-masq.sh` + `setup_routes_on_bm.py` so VM can reach `172.31.30.<SWITCH_ID>` |

### In the K8s / KNE cluster (must already be present)

| Component | Role for this topology |
|---|---|
| **meshnet** | Creates `eth1`… links between leaves, spines, superspines, and OTG |
| **MetalLB** | LoadBalancer IPs for Ixia-c controller / port services (`172.18.0.x`) |
| **ixiatg-op / KENG operator** | Expands `vendor: KEYSIGHT` node `otg` into `otg-controller` + `otg-port-eth1..4` |
| **kindnet + CoreDNS + br_netfilter** | Service DNS so controller can reach `*.svc.cluster.local` ports |
| **local-path-provisioner** | PVCs if Ixia / operators request storage |
| **Privileged pods + `/dev/kvm`** | VS containers need KVM |

cEOS / SR Linux / Lemming operators are installed by `kne deploy` but **not used** by `min-5clos-otg.pb.txt`.

### Images that must be in the kind node before / during create

**Switch (required before create):**

```text
docker.io/library/supersonic-vs:latest
```

**Ixia-c (from `~/kne/manifests/keysight/ixiatg-configmap.yaml`; pre-pull recommended):**

```text
ghcr.io/open-traffic-generator/keng-controller:1.61.0-1
ghcr.io/open-traffic-generator/otg-gnmi-server:1.61.0
ghcr.io/open-traffic-generator/ixia-c-traffic-engine:1.8.0.544
ghcr.io/open-traffic-generator/ixia-c-protocol-engine:1.00.0.534
```

Load pattern used on this VM:

```bash
docker run -d --restart=always -p 5000:5000 --name registry registry:2
# tag/push supersonic-vs:latest -> localhost:5000/supersonic-vs:latest

# Inside kne-control-plane: hosts.toml + insecure mirror in config.toml
sudo docker exec kne-control-plane bash -c '
mkdir -p /etc/containerd/certs.d/172.17.0.1:5000
cat > /etc/containerd/certs.d/172.17.0.1:5000/hosts.toml <<EOF
server = "http://172.17.0.1:5000"
[host."http://172.17.0.1:5000"]
  capabilities = ["pull", "resolve"]
  skip_verify = true
EOF
grep -q "172.17.0.1:5000" /etc/containerd/config.toml || cat >> /etc/containerd/config.toml <<EOF

[plugins."io.containerd.grpc.v1.cri".registry.mirrors."172.17.0.1:5000"]
  endpoint = ["http://172.17.0.1:5000"]
[plugins."io.containerd.grpc.v1.cri".registry.configs."172.17.0.1:5000".tls]
  insecure_skip_verify = true
EOF
systemctl restart containerd
'

sudo docker exec kne-control-plane crictl pull 172.17.0.1:5000/supersonic-vs:latest
sudo docker exec kne-control-plane ctr -n k8s.io images tag \
  172.17.0.1:5000/supersonic-vs:latest docker.io/library/supersonic-vs:latest
```

On this run, `supersonic-vs:latest` was copied from `sonicvs-kne` (`10.128.0.25:5000`) via `docker save | docker load`, then pushed to the local registry and pulled into kind as above.

### After `kne create` (not part of install, but needed for a usable lab)

```bash
kne create min-5clos-otg.pb.txt
# wait for pods in namespace 30
# then (from caspian-kne on the old lab host, or equivalent):
#   bash fix-masq.sh min-5clos-otg.pb.txt
#   python3 setup_routes_on_bm.py min-5clos-otg.pb.txt --sonic-only
# then BGP / OTG scripts under min-5clos-kne/
```

Expected pods in namespace `30`:

```text
leaf1..leaf4, spine1..spine4, superspine1, superspine2
otg-controller, otg-port-eth1 .. otg-port-eth4
```

Mgmt addressing: `172.31.30.<SWITCH_ID>` (e.g. leaf1 → `172.31.30.1`).

---

## 6. How OTG works (and why it matters for dataplane infra)

Slides (NANOG-style, 16:9, 7 slides):
- **PowerPoint:** [`OTG_dataplane_testing_slides.pptx`](OTG_dataplane_testing_slides.pptx)
- HTML alternate: [`OTG_dataplane_testing_slides.html`](OTG_dataplane_testing_slides.html)

Style reference: [NANOG95 SONiC-VPP](https://storage.googleapis.com/site-media-prod/meetings/NANOG95/5510/20251025_Venkat_Sonic-Vpp_-_v1.pdf)
(title → agenda → architecture → value → call to action).

### What OTG is

**Open Traffic Generator (OTG)** is a vendor-neutral model for traffic ports, devices,
flows, and metrics. On this lab we run the **Ixia-c / KENG** software implementation
that KNE understands as `vendor: KEYSIGHT`. Tests drive it with **snappi** (Python)
against the controller HTTPS API.

It is meant for **functional dataplane checks** (reachability, loss, counters) on a
GCP / kind host — not silicon line-rate. Same API shape can later target hardware TG.

### How it is deployed in KNE

```text
min-5clos-otg.pb.txt
  nodes { name: "otg"  vendor: KEYSIGHT ... }
        │
        ▼  ixiatg-op / KENG operator
  ┌─────────────────┐     ┌──────────────────────────┐
  │ otg-controller  │────▶│ MetalLB https://…:8443   │  snappi set_config
  │ + otg-gnmi      │     └──────────────────────────┘
  └────────┬────────┘
           │ cluster DNS → *.svc.cluster.local
           ▼
  otg-port-eth1 .. eth4   (traffic-engine + protocol-engine)
           │
           ▼  meshnet veth
  leaf1..leaf4 eth1       (SONiC VS pods)
```

There is **no** pod named `otg`. The IxiaTG CR expands into controller + port pods.

| Piece | Role |
|---|---|
| Topology `KEYSIGHT` node | Declares ports (`eth1`…`eth4`) |
| **ixiatg-op** | Creates Deployments / Services from the CR |
| **MetalLB** | Publishes controller/port LBs on `172.18.0.x` (VM-local) |
| **meshnet** | Cables OTG ports into leaves like any other link |
| **CoreDNS + br_netfilter** | Controller must resolve port Services by name |

### Control path vs data path

1. **Control:** on the VM, snappi → `https://172.18.0.50:8443` → controller maps
   location names (`eth1`, …) to port pods → engines arm TX/RX.
2. **Data:** frames leave `otg-port-ethN`, cross meshnet into `leafN`, then through
   the Clos (eBGP or static). Flow metrics come back via the API; switch counters
   via SONiC CLI.

Port `location` in snappi must be the **topology interface name**, not the LB IP.

### How this helps build infrastructure with dataplane testing

| Infra layer | OTG contribution |
|---|---|
| **VS image bring-up** | Prove a new `supersonic-vs` image forwards edge↔edge, not only boots |
| **Fabric as code** | Clos in `pb.txt` + traffic in snappi scripts → repeatable lab / CI gate |
| **Feature development** | ACL, eBPF, routing, ECMP — inject traffic without booking hardware TG |
| **API continuity** | snappi stays useful if you later move the same tests to hardware OTG |
| **Cost / elasticity** | Nested-virt GCP VM + kind replaces a fixed TG rack for functional tests |

**Limits to design for:** throughput and latency are bounded by veth + QEMU + VM CPU.
Use OTG here as a **dataplane gate** (does it forward? any loss?), not a perf bench.

### Verified on sonicvs2-kne

- IxiaTG `otg` state `DEPLOYED`; controller + 4 port pods Running
- `GET /config` → 200; snappi `set_config` with `eth1`–`eth4` OK
- Endpoint: `https://172.18.0.50:8443`

---

## 7. Deployed on this VM (2026-12-17)

```bash
kne create ~/min-5clos-otg.pb.txt   # namespace 30
```

All pods Running: 10 switches + `otg-controller` + `otg-port-eth1..4`.  
OTG HTTPS LB: `https://172.18.0.50:8443`.  
Switch mgmt (after routes): `172.31.30.<SWITCH_ID>`.

Helpers copied to `~/caspian-kne/` (`fix-masq.sh`, `setup_routes_on_bm.py`) — not run yet; needed before SSH/BGP to switches.

---

## 8. Quick verify commands

```bash
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
kind get clusters
kubectl get nodes
kubectl get pods -A
kubectl get ipaddresspool -n metallb-system
sudo docker exec kne-control-plane crictl images | grep -E 'supersonic|ixia|keng|otg'
kubectl get pods -n 30 -o wide   # after topology create
```

Teardown topology only (keep cluster):

```bash
kne delete min-5clos-otg.pb.txt
```

Do **not** run `kne teardown` unless you intend to destroy the kind cluster.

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

## 6. Traffic testing with Ixia-c + OTG on KNE

Slides: [`OTG_dataplane_testing_slides.pptx`](OTG_dataplane_testing_slides.pptx)

### In short

**Traffic testing with Ixia-c inside KNE, using the OTG framework to generate
test packets** against **skyos-vs** switches — as standard lab infrastructure.

### How OTG works

1. **Intent** — User creates Flow(s) from the topology and sends them to the
   **OTG-controller** (snappi / HTTPS).
2. **OTG-controller** — Delivers that intent: creates the Flow and pushes it to
   the Ixia-c **port PODs** in the topology namespace (`otg-port-eth1`…).
3. **Dataplane** — Each port POD sends traffic into its leaf (e.g. leaf1).
   **skyos-vs** routes/switches per switch config; counters prove the path.

### Why we needed it

- SSH / BGP “looks fine” is not a dataplane proof.
- **Scapy (and one-off scripts) cannot keep up** for multi-port, long-running,
  counter-clean fabric validation.
- We need a real traffic product next to the switches, driven by one API (OTG / snappi).

### The stack (picture in the pptx)

```text
┌─────────────────────────────────────────────┐
│  GCP VM   (compute)                         │
│  ┌───────────────────────────────────────┐  │
│  │  kind cluster                         │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │  KNE  (topo + meshnet + ops)    │  │  │
│  │  │                                 │  │  │
│  │  │  skyos-vs switches  │  Ixia-c   │  │  │
│  │  │  (Clos under test)  │  (OTG)    │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘

VM → kind cluster → KNE → Ixia-c (uses OTG) + skyos-vs
```

### Infra model — it’s compute

- This is a **change to existing KNE**, not a new island.
- Whole **dataplane + traffic generator** is scalable.
- Bigger fabric or more TG ports → **buy more compute. That’s it.**

### How we tested (min-5clos)

Topology shape from [containerlab min-5clos](https://containerlab.dev/lab-examples/min-5clos/) —
clients replaced by Ixia-c / OTG. Slides include the Clos picture, code snapshot,
and live counters.

**Run:** continuous ~1000 pps `c1→c4` (cross-pod via superspine), eBGP on fabric.

| Node | What we saw |
|---|---|
| **leaf1** `Ethernet0` (OTG) | ~**987 pps** RX, RX_OK ≈ 13M |
| **spine1** uplink | TX_OK ≈ 13M toward superspine |
| **superspine1** | ~**992 pps** on the cross-pod path |
| **OTG flow** | tx 13,014,351 / rx 13,014,348 / **lost 3** |

### Checked on sonicvs2-kne (platform)

- Ixia-c controller + 4 port pods Running; OTG `set_config` OK
- API: `https://172.18.0.50:8443`
- Switch image name in docs/slides: **skyos-vs**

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

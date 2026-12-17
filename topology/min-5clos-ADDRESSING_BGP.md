# min-5clos: BGP instead of static routes

Cabling stays in `min-5clos-otg.pb.txt`. Client host IPs stay on OTG. The fabric
**learns and pushes** client prefixes with eBGP — no `config route add` statics.

## Port map (KNE eth → SONiC)

`ethN` → `Ethernet{(N-1)*4}` (same as the leaf-spine lab):

| KNE | SONiC     |
|-----|-----------|
| eth1 | Ethernet0 |
| eth2 | Ethernet4 |
| eth3 | Ethernet8 |
| …   | …         |

## Client subnets (OTG has the host IPs)

| OTG port | Leaf  | Leaf IP     | Client IP   | Prefix       |
|----------|-------|-------------|-------------|--------------|
| eth1     | leaf1 | 10.10.1.1/24 | 10.10.1.2/24 | 10.10.1.0/24 |
| eth2     | leaf2 | 10.10.2.1/24 | 10.10.2.2/24 | 10.10.2.0/24 |
| eth3     | leaf3 | 10.10.3.1/24 | 10.10.3.2/24 | 10.10.3.0/24 |
| eth4     | leaf4 | 10.10.4.1/24 | 10.10.4.2/24 | 10.10.4.0/24 |

Gateway for each client = the leaf IP. Leaves **originate** these `/24`s into BGP
(`network` statement). Spines/superspines only transit.

## ASN plan (unique eBGP ASN per switch)

| Node         | ASN   | Mgmt (TOPO_ID=30) |
|--------------|-------|-------------------|
| leaf1..4     | 65001..65004 | 172.31.30.1..4 |
| spine1..4    | 65101..65104 | 172.31.30.101..104 |
| superspine1/2| 65201 / 65202 | 172.31.30.201 / .202 |

## Underlay

Point-to-point `/30`s on every fabric link (including the 4× leaf–spine
bundles). eBGP on every link → ECMP. Full table is applied by
`configure_bgp_fabric.py`.

## Apply

```bash
# from a host that can reach switch mgmt (after setup_routes_on_bm)
export SONIC_PASS=YourPaSsWoRd   # optional; default is YourPaSsWoRd
python3 configure_bgp_fabric.py

# traffic (IPs only on OTG — fabric routes via BGP)
~/otg-venv/bin/python otg_bgp_test.py
```

## Verify

```bash
ssh admin@172.31.30.1 'vtysh -c "show bgp summary" -c "show ip route bgp"'
ssh admin@172.31.30.101 'vtysh -c "show bgp ipv4 uni"'
```

Expect each leaf to advertise its `10.10.X.0/24` and every other leaf to install
it via BGP (AS path leaf→spine→superspine→spine→leaf).

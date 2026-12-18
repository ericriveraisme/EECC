# EECC
Eric's Electrical Co-op Corp — JNCIS-SP (JN0-364) Service Provider Lab (Junos OS / Containerlab / RHEL 10)


# EECC — Eric's Electrical Co-op Corp (Service Provider Lab)

A simulated regional electric cooperative service-provider backbone built on **Junos OS 26.2** (`vJunos-router` and `vJunos-switch`) inside **Containerlab** on **RHEL 10**.

This repository documents a **manual-first engineering workflow**: every routing instance, protocol adjacency, BGP attribute policy, MPLS LSP, and Layer 2 protection mechanism is built, verified, and broken/repaired by hand via the Junos CLI in preparation for **JNCIS-SP (`JN0-364`)**, followed by Ansible/PyEZ CI/CD validation and a public live-traffic telemetry dashboard.

---

## Architecture Overview

```text
                  [ TRANSIT-A (AS 65100) ]       [ TRANSIT-B (AS 65200) ]
                      |              |                      |
                  ge-0/0/0       ge-0/0/1               ge-0/0/0
                      |              |                      |
                      |              +-------+              |
                      |                      |              |
                  ge-0/0/0               ge-0/0/0       ge-0/0/3
                      |                      |              |
                [ EECC-PE1 ]------------[ EECC-PE2 ]--------+
                  |      \                /      |
                  |       \  [EECC-RR1]  /       |
                  |        \ (AS 65000) /        |
                  |         \          /         |
                [ EECC-P1 ]==============[ EECC-P2 ]   (IS-IS L2 / MPLS / LDP / RSVP-TE)
                  |                              |
              (ae0 LACP)                     (ae0 LACP)
                  |                              |
                [ EECC-SW1 ]------------[ EECC-SW2 ]   (Q-in-Q / MSTP / VRRP + BFD)
                  |                              |
          [ HOST-MEMBER-1 ]              [ HOST-MEMBER-2 ]
```

### Core Design Principles

1. **Clean Master Routing Table (`inet.0` / `inet6.0`):** Reserved strictly for EECC infrastructure loopbacks (`10.255.0.0/24`) and point-to-point transport links (`10.255.1.0/24`).
2. **Routing Instance Isolation:** Customer co-op networks (`CUST-COOP-A`), out-of-band management (`MGMT-OOB`), and policy-steered transit flows (`FBF-STEER-B`) are isolated from `inet.0` using `virtual-router` and `forwarding` instances paired with `rib-groups`.
3. **Manual CLI Mastery Before Automation:** All topologies in `topologies/` are built and verified manually before introducing GitHub Actions `commit check` pipelines and live telemetry exports.

---

## Node & Autonomous System Inventory

| Node | Platform (`Containerlab` Kind) | ASN | Role | Loopback0 (`IPv4` / `IPv6`) |
| :--- | :--- | :--- | :--- | :--- |
| `EECC-P1` | `juniper_vjunosrouter` | `AS 65000` | Core Provider Transit Router (IS-IS L2, MPLS, LDP, RSVP-TE) | `10.255.0.1/32` / `2001:db8:eecc::1/128` |
| `EECC-P2` | `juniper_vjunosrouter` | `AS 65000` | Core Provider Transit Router (IS-IS L2, MPLS, LDP, RSVP-TE) | `10.255.0.2/32` / `2001:db8:eecc::2/128` |
| `EECC-RR1` | `juniper_vjunosrouter` | `AS 65000` | Dedicated iBGP Route Reflector (`cluster-id 10.255.0.10`) | `10.255.0.10/32` / `2001:db8:eecc::10/128` |
| `EECC-PE1` | `juniper_vjunosrouter` | `AS 65000` | Provider Edge (eBGP to `AS 65100`, Member Co-op Aggregation) | `10.255.0.11/32` / `2001:db8:eecc::11/128` |
| `EECC-PE2` | `juniper_vjunosrouter` | `AS 65000` | Provider Edge (eBGP to `AS 65100` & `AS 65200`, FBF Exit) | `10.255.0.12/32` / `2001:db8:eecc::12/128` |
| `EECC-SW1` | `juniper_vjunosswitch` | — | Member Aggregation Switch (Q-in-Q, MSTP, LACP `ae0`, VRRP) | `10.255.0.21/32` / `2001:db8:eecc::21/128` |
| `EECC-SW2` | `juniper_vjunosswitch` | — | Member Aggregation Switch (Q-in-Q, MSTP, LACP `ae0`, VRRP) | `10.255.0.22/32` / `2001:db8:eecc::22/128` |
| `TRANSIT-A` | `juniper_vjunosrouter` | `AS 65100` | Primary Upstream Transit Peer (Dual-Homed eBGP & Multipath) | `10.255.100.1/32` / `2001:db8:6510::1/128` |
| `TRANSIT-B` | `juniper_vjunosrouter` | `AS 65200` | Secondary Transit Peer (AS-Path Prepend, MED & FBF Target) | `10.255.200.1/32` / `2001:db8:6520::1/128` |
| `HOST-*` | `linux` (Alpine) | — | Traffic & Policer Verification (`iperf3`, `curl`, `ping`, `mtr`) | `10.100.x.x/24` |

---

## JNCIS-SP (`JN0-364`) Lab Progression

* **`topologies/01-routing-instances-fbf/`** — Longest-prefix vs. preference resolution, `aggregate` (`reject`) vs. `generate`, `martians`, `virtual-router` (`MGMT-OOB`, `CUST-COOP-A`), `rib-groups`, `forwarding` instances (FBF), per-flow load balancing, and firewall policers.
* **`topologies/02-ospf-multiarea-v3/`** — Multi-area OSPFv2 & OSPFv3 (`Area 0`, stub, totally stubby, NSSA, virtual links), LSA types `1–5` and `7`, MD5/IPsec authentication, and export policies.
* **`topologies/03-isis-dualstack-core/`** — Dual-stack IS-IS (`Level 1` / `Level 2`), DIS election, `wide-metrics-only`, `reference-bandwidth`, and L2-to-L1 route leaking.
* **`topologies/04-bgp-rr-multipath/`** — iBGP Route Reflection (`Originator-ID`, `Cluster-List`), eBGP multi-homing (`AS 65100` / `AS 65200`), `Local Preference`, `AS-Path`, `MED`, communities, and BGP `multipath`.
* **`topologies/05-l2-qinq-mstp-ha/`** — `virtual-switch`, 802.1ad Q-in-Q provider bridging, `irb` gateways, RSTP/MSTP/VSTP, `root-protection`, `bpdu-block-on-edge`, LACP `ae0`, VRRP, single/multihop BFD, GRE tunnels, and GR/GRES/NSR.
* **`topologies/06-mpls-ldp-rsvp-sr/`** — MPLS label operations (`push`/`swap`/`pop`), PHP vs. `explicit-null`, `inet.3` vs. `mpls.0`, static LSPs, LDP (`ldp-synchronization`), RSVP-TE (CSPF, EROs, `admin-groups`, Fast Reroute), and SR-MPLS.
* **`topologies/99-eecc-full-backbone/`** — Full integrated EECC service-provider simulation.

---

## Host Environment & Quick Start

* **Host:** Linux Host Lab (RHEL 10 Minimal/Server, 64 GB RAM, KVM enabled, Docker CE, Containerlab)
* **Containerlab Interface Mapping Note:** On both `juniper_vjunosrouter` and `juniper_vjunosswitch`, Containerlab `eth0` maps to management (`fxp0`), while `eth1` maps to the first data port `ge-0/0/0`.

```bash
# Deploy a topology module
sudo containerlab deploy -t topologies/01-routing-instances-fbf/eecc-01.clab.yml

# Connect to a router CLI
ssh admin@clab-eecc-01-EECC-PE1

# Tear down and clean up
sudo containerlab destroy -t topologies/01-routing-instances-fbf/eecc-01.clab.yml --cleanup
```

---

## Roadmap

- [x] Pass JNCIA-Junos (`JN0-106`) — December 15, 2026 (87%)
- [ ] Stand up RHEL 10 + Containerlab dual-boot environment on Bahamut-Linux
- [ ] Complete manual CLI build & break/fix verification across Labs `01`–`06`
- [ ] Pass JNCIS-SP (`JN0-364`)
- [ ] Add Ansible/PyEZ `commit check` CI/CD workflows & publish live traffic dashboard



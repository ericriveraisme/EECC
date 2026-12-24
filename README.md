# EECC — Eric's Electrical Co-op Corp (Service Provider Lab)

A service-provider lab for a simulated regional electric cooperative, using **Junos OS 26.2** and **Containerlab** on **RHEL 10**. The current Day 1 environment runs three `vJunos-router` nodes; the larger backbone, including `vJunos-switch` nodes, is planned.

This repository documents a **manual-first engineering workflow** for **JNCIS-SP (`JN0-364`)**: build, verify, and break/repair routing and switching features via the Junos CLI before introducing planned Ansible/PyEZ CI/CD validation and a public live-traffic telemetry dashboard.

---

## Current Topologies

The Day 1 environment uses **RHEL 10.3** on `ifrit-rhel`, dual-booted with Ubuntu, with Containerlab and rootful Podman. The repository currently contains:

| Lab | Status | Description |
| :--- | :--- | :--- |
| [Three-router triangle (`sp-tri`)](labs/sp-tri/README.md) | Day 1 build in progress | Three interconnected vJunos routers and configuration snapshots. |
| [Router and host smoke topology](labs/smoke/README.md) | Topology defined | One vJunos router and an Alpine host. |

[Day 1 setup and operations runbook](docs/runbooks/day-1-setup.md) | [RHEL host update checklist](docs/runbooks/rhel-host-migration.md) | [Lab documentation template](templates/lab-readme.md) | [Troubleshooting template](templates/troubleshooting.md)

### Current `sp-tri` Topology

```text
                  [ r1 ]-------------[ r2 ]
                     \               /
                      \             /
                       \           /
                          [ r3 ]
```

| Link | Junos interfaces | Addresses in saved snapshots |
| :--- | :--- | :--- |
| `r1` — `r2` | `r1 ge-0/0/0` — `r2 ge-0/0/0` | `10.0.12.1/30` — `10.0.12.2/30` |
| `r1` — `r3` | `r1 ge-0/0/1` — `r3 ge-0/0/1` | Not shown |
| `r2` — `r3` | `r2 ge-0/0/1` — `r3 ge-0/0/0` | Not shown |

The diagram shows topology wiring; it does not imply that every link has been configured or verified.

The [Day 1 runbook](docs/runbooks/day-1-setup.md) documents setup, deployment, snapshotting, cold storage, and teardown. These initial topologies are distinct from the planned numbered labs below.

---

## Planned Backbone Architecture (FUTURE)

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

[Planned design principles and node inventory](docs/architecture.md)

---

## Planned JNCIS-SP (`JN0-364`) Lab Progression

These numbered topology modules are planned; the current Day 1 files are under `labs/`.

* **`labs/01-routing-instances-fbf/`** — Longest-prefix vs. preference resolution, `aggregate` (`reject`) vs. `generate`, `martians`, `virtual-router` (`MGMT-OOB`, `CUST-COOP-A`), `rib-groups`, `forwarding` instances (FBF), per-flow load balancing, and firewall policers.
* **`labs/02-ospf-multiarea-v3/`** — Multi-area OSPFv2 & OSPFv3 (`Area 0`, stub, totally stubby, NSSA, virtual links), LSA types `1–5` and `7`, MD5/IPsec authentication, and export policies.
* **`labs/03-isis-dualstack-core/`** — Dual-stack IS-IS (`Level 1` / `Level 2`), DIS election, `wide-metrics-only`, `reference-bandwidth`, and L2-to-L1 route leaking.
* **`labs/04-bgp-rr-multipath/`** — iBGP Route Reflection (`Originator-ID`, `Cluster-List`), eBGP multi-homing (`AS 65100` / `AS 65200`), `Local Preference`, `AS-Path`, `MED`, communities, and BGP `multipath`.
* **`labs/05-l2-qinq-mstp-ha/`** — `virtual-switch`, 802.1ad Q-in-Q provider bridging, `irb` gateways, RSTP/MSTP/VSTP, `root-protection`, `bpdu-block-on-edge`, LACP `ae0`, VRRP, single/multihop BFD, GRE tunnels, and GR/GRES/NSR.
* **`labs/06-mpls-ldp-rsvp-sr/`** — MPLS label operations (`push`/`swap`/`pop`), PHP vs. `explicit-null`, `inet.3` vs. `mpls.0`, static LSPs, LDP (`ldp-synchronization`), RSVP-TE (CSPF, EROs, `admin-groups`, Fast Reroute), and SR-MPLS.
* **`labs/99-eecc-full-backbone/`** — Full integrated EECC service-provider simulation.

---

## Host Environment & Quick Start

* **Host:** `ifrit-rhel` (RHEL 10.3, dual-booted with Ubuntu, KVM, rootful Podman, and Containerlab)
* **Containerlab Interface Mapping Note:** On both `juniper_vjunosrouter` and `juniper_vjunosswitch`, Containerlab `eth0` maps to management (`fxp0`), while `eth1` maps to the first data port `ge-0/0/0`.

```bash
# Deploy the Day 1 topology using Podman
sudo containerlab deploy --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml

# Inspect the lab for router management addresses
sudo containerlab inspect --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml

# With the local snapshot helper configured, snapshot and push filtered copies
lab-snap sp-tri --push

# Tear down after taking a snapshot
sudo containerlab destroy --runtime podman -t ~/labs/eecc/labs/sp-tri/sp-tri.clab.yml --cleanup
```

The commands assume the repository is at `~/labs/eecc` and the local lab helpers are configured. **Update the host's existing snapshot helper for the new layout before using it**; the repository move does not update it automatically. Raw snapshots are kept locally and copied to `/mnt/eecc-cold` when it is mounted read-write. `--push` publishes without pausing, and redaction is not exhaustive; see the [Day 1 runbook](docs/runbooks/day-1-setup.md) before use.

---

## Roadmap

- [x] Pass JNCIA-Junos (`JN0-106`) — December 15, 2026 (87%)
- [x] Stand up RHEL 10 + Containerlab dual-boot lab environment
- [ ] Complete manual CLI build & break/fix verification across Labs `01`–`06`
- [ ] Pass JNCIS-SP (`JN0-364`)
- [ ] Add Ansible/PyEZ `commit check` CI/CD workflows & publish live traffic dashboard



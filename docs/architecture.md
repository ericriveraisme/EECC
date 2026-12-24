# Planned Backbone Architecture

[Project overview](../README.md) | [Current sp-tri lab](../labs/sp-tri/README.md)

This design is a future goal, not a description of the current Day 1 topology. See the [project overview](../README.md#planned-backbone-architecture-future) for the planned diagram.

## Design Principles

1. **Clean master tables:** Reserve `inet.0` and `inet6.0` for infrastructure loopbacks and point-to-point transport links, including IPv4 ranges `10.255.0.0/24` and `10.255.1.0/24`.
2. **Routing instance isolation:** Isolate customer (`CUST-COOP-A`), management (`MGMT-OOB`), and policy-steered transit (`FBF-STEER-B`) traffic using `virtual-router` and `forwarding` instances with `rib-groups`.
3. **Manual CLI before automation:** Build and verify the numbered labs by hand before introducing CI/CD validation and live telemetry.

## Planned Node & Autonomous System Inventory

| Node | Containerlab kind | ASN | Planned role | Loopback (`IPv4` / `IPv6`) |
| :--- | :--- | :--- | :--- | :--- |
| `EECC-P1` | `juniper_vjunosrouter` | `AS 65000` | Core transit: IS-IS L2, MPLS, LDP, RSVP-TE | `10.255.0.1/32` / `2001:db8:eecc::1/128` |
| `EECC-P2` | `juniper_vjunosrouter` | `AS 65000` | Core transit: IS-IS L2, MPLS, LDP, RSVP-TE | `10.255.0.2/32` / `2001:db8:eecc::2/128` |
| `EECC-RR1` | `juniper_vjunosrouter` | `AS 65000` | iBGP route reflector, cluster ID `10.255.0.10` | `10.255.0.10/32` / `2001:db8:eecc::10/128` |
| `EECC-PE1` | `juniper_vjunosrouter` | `AS 65000` | Provider edge, transit and member aggregation | `10.255.0.11/32` / `2001:db8:eecc::11/128` |
| `EECC-PE2` | `juniper_vjunosrouter` | `AS 65000` | Provider edge, transit and FBF exit | `10.255.0.12/32` / `2001:db8:eecc::12/128` |
| `EECC-SW1` | `juniper_vjunosswitch` | — | Member aggregation: Q-in-Q, MSTP, LACP, VRRP | `10.255.0.21/32` / `2001:db8:eecc::21/128` |
| `EECC-SW2` | `juniper_vjunosswitch` | — | Member aggregation: Q-in-Q, MSTP, LACP, VRRP | `10.255.0.22/32` / `2001:db8:eecc::22/128` |
| `TRANSIT-A` | `juniper_vjunosrouter` | `AS 65100` | Primary upstream transit peer | `10.255.100.1/32` / `2001:db8:6510::1/128` |
| `TRANSIT-B` | `juniper_vjunosrouter` | `AS 65200` | Secondary upstream transit peer | `10.255.200.1/32` / `2001:db8:6520::1/128` |
| `HOST-*` | `linux` (Alpine) | — | Traffic and policer verification | `10.100.x.x/24` |

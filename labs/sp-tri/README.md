# Three-Router Triangle (`sp-tri`)

[Project overview](../../README.md) | [Day 1 runbook](../../docs/runbooks/day-1-setup.md) | [Topology file](sp-tri.clab.yml) | [Configuration snapshots](configs/)

**Status:** Day 1 build in progress. The topology defines three vJunos routers; saved snapshots contain addressing for the `r1`–`r2` link. The repository does not yet document observed ping results or verification of all links.

## Objective

Establish a three-router foundation for manually building, verifying, and troubleshooting JNCIS-SP protocols.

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

## Prerequisites and Deployment

The lab uses RHEL 10.3, KVM, rootful Podman, Containerlab, and a locally built `localhost/vrnetlab/juniper_vjunos-router:26.2R1.7` image. Obtain the Junos image through the appropriate Juniper channels. From the repository root:

```bash
sudo containerlab deploy --runtime podman -t labs/sp-tri/sp-tri.clab.yml
sudo containerlab inspect --runtime podman -t labs/sp-tri/sp-tri.clab.yml
```

The topology does not specify startup configs. The saved `.set` files are redacted records, not automatically loaded configurations; see the [runbook](../../docs/runbooks/day-1-setup.md) for manual configuration and snapshots.

## Verification and Next Steps

The runbook provides interface inspection and an example ping for `r1` to `r2`. Record actual sanitized output and any break/fix investigation here once performed; do not treat the topology diagram as proof of connectivity.

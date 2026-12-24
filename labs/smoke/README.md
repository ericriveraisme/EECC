# Router and Host Smoke Topology

[Project overview](../../README.md) | [Topology file](smoke.clab.yml) | [Day 1 runbook](../../docs/runbooks/day-1-setup.md)

**Status:** Topology defined; observed connectivity results are not documented here.

```text
   [ r1: vJunos-router ] -------- [ host1: Alpine Linux ]
         ge-0/0/0                         eth1
                                      10.0.12.2/30
```

The topology defines the host address and link, but does not configure the router's data-plane address. It uses the same locally built vJunos image described in the [sp-tri prerequisites](../sp-tri/README.md#prerequisites-and-deployment), plus `docker.io/library/alpine:latest`.

From the repository root:

```bash
sudo containerlab deploy --runtime podman -t labs/smoke/smoke.clab.yml
sudo containerlab inspect --runtime podman -t labs/smoke/smoke.clab.yml
```

Configure and verify the router interface before recording connectivity results. This is a separate topology from `sp-tri`.

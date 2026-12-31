# CKNE Prerequisite 02b-2 — Egress NAT, policy & persistence

Hands-on lab files for the CKNE course.

Read and prove the Kubernetes node rules for egress NAT, network policy, and
iptables persistence in a disposable container: `MASQUERADE`, hairpin SNAT,
`FORWARD` allow/deny policy, and `iptables-save` / `iptables-restore`.

## What you will do

- Run a disposable netshoot container and inspect its nat and filter rules.
- Write the CNI-style Pod-to-internet `MASQUERADE` rule and prove matches with counters.
- Explain hairpin SNAT and how `--mark 0x4000/0x4000` matches the kube-proxy mark bit.
- Read `!` as negation and verify why Pod egress appears with the node IP.
- Translate a NetworkPolicy into `FORWARD` allow/deny rules and prove the verdicts.
- Save rules with `iptables-save` and restore them with `iptables-restore`.
- Recreate the `KUBE-SERVICES` → `KUBE-SVC-DEMO` DNAT path and inspect packet counters.

## Contents

- `tasks.md` — the hands-on tasks, reference commands, and verification steps.

## Requirements

- Linux host with Docker and permission to run containers.
- No Kubernetes cluster is required; the lab simulates node networking on a single host.
- The container needs `CAP_NET_ADMIN` for iptables and `CAP_NET_RAW` for raw-socket tools.
- The walkthrough uses `nicolaka/netshoot:latest`, which includes iptables, iproute2, and netcat.

## Run

```bash
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
```

Then follow [`tasks.md`](tasks.md). Use a throwaway container: `MASQUERADE` and
`FORWARD` rules can affect host traffic if applied outside the lab namespace.

## Companion material

The video, recordings, slides, narration scripts, and rendering configuration
live outside this repository. This prerequisite builds on **CKNE Prerequisite
02a — iptables Fundamentals** and **CKNE Prerequisite 02b-1 — Kubernetes
Services & NodePort**, and continues with **CKNE Prerequisite 03 — DNS**.

## Trademarks

Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries. Kubernetes® and CKNE are trademarks or registered trademarks of The Linux Foundation. KubeKernel is not affiliated with, sponsored by, or endorsed by The Linux Foundation or the Cloud Native Computing Foundation.

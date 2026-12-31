# Foundational Concepts and Tools Prerequisite 02b-2 – Egress NAT, policy & persistence

Builds on Prerequisite 02a – iptables fundamentals and Prerequisite 02b-1 – Kubernetes Services & NodePort.
The fake demo endpoints are not a working application. See
visual recording and its application in
Lab 02 Service NAT.

**Covers prereqs for:** lab01-cni (egress SNAT), lab03-traffic (fixed egress IP), lab04-security (NetworkPolicy enforcement with Cilium)

This episode covers source NAT and MASQUERADE, NetworkPolicy rule ordering, and saving/restoring rules with counters.

---

## Setup

```bash
# Run as root or with CAP_NET_ADMIN — use docker-in-docker or a real VM
docker run --rm -it --cap-add NET_ADMIN --cap-add NET_RAW \
  --name p02-netlab nicolaka/netshoot:latest bash
# netshoot is a disposable Linux networking toolbox image with iptables, iproute2,
# netcat, tcpdump and ping; here it stands in for a Kubernetes node network namespace.
# `nc -zv 10.96.0.10 80` tests the fake Service port: -z is zero-I/O mode (connect
# only, no data) and -v is verbose; no endpoint answers, but the first SYN bumps counters.
# The video runs the same image detached with `sleep infinity` and prefixes each command
# with `docker exec p02-netlab`.
```

---

---

## Task 1 – MASQUERADE (Pod-to-Internet SNAT)

```bash
# SNAT rewrites the source address; MASQUERADE is dynamic SNAT to the outgoing interface IP;
# conntrack remembers the mapping so replies reach the original connection.
# Hairpin: a Pod connects to a Service whose chosen endpoint is that same Pod.
# The client expects replies from the Virtual IP (VIP); SNAT/MASQUERADE returns the reply
# through the node and conntrack reverses it back to the Virtual IP.
# kube-proxy marks Service packets needing SNAT with a bit in the 32-bit kernel packet mark,
# for example hairpin Pod-to-Service traffic or NodePort traffic:
# -A KUBE-POSTROUTING -m mark --mark 0x4000/0x4000 -j MASQUERADE
# --mark VALUE/MASK matches (mark & MASK) == VALUE. Earlier kube-proxy rules set that bit;
# if it is set, MASQUERADE rewrites the source.

# Manual example of the CNI's Pod-to-internet egress rule (kindnet normally writes it;
# this is not kube-proxy's marked Service rule):
# Read a rule as match conditions -> target: -s = source CIDR, -d = destination CIDR,
# -p = protocol, --dport = destination port, -j = target action.
# ! negates the next match: ! -d 10.244.0.0/16 means destination NOT in the Pod CIDR.
iptables -t nat -A POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -j MASQUERADE
# Packets from pods leaving the cluster get the node's IP as source

# curl ifconfig.me asks an external service which source IP it sees; from a pod it
# returns the NODE IP, not the pod IP, proving egress MASQUERADE
# Egress gateway (lab03) overrides this with a FIXED IP instead of MASQUERADE

iptables -t nat -D POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -j MASQUERADE
```

---

---

## Task 2 – NetworkPolicy and iptables (Conceptual)

Standard Kubernetes NetworkPolicy is enforced by the CNI plugin.
An iptables-based CNI translates policies to iptables `FORWARD` rules; kindnet does not enforce NetworkPolicy, which is why lab04 installs Cilium and covers Cilium/Hubble debugging.

Example NetworkPolicy simulated by the Task 2 rules below (`app=server` is our demo
Pod `10.244.2.5`; allowed clients are in `10.244.1.0/24`):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-to-server
spec:
  podSelector:
    matchLabels:
      app: server
  policyTypes: [Ingress]
  ingress:
    - from:
        - ipBlock:
            cidr: 10.244.1.0/24
```

```bash
# Conceptual iptables NetworkPolicy model (kindnet does not enforce NetworkPolicy;
# lab04 installs Cilium and covers Cilium/Hubble debugging).
# Default deny a Pod subnet, then insert ACCEPT above it:
iptables -A FORWARD -d 10.244.2.0/24 -j DROP
iptables -I FORWARD -d 10.244.2.5/32 -s 10.244.1.0/24 -j ACCEPT
iptables -L FORWARD -n --line-numbers
iptables -F FORWARD

# -A appends, -I inserts at the top; first match wins, so ACCEPT must be above DROP.
# Cilium uses eBPF programs (small in-kernel packet programs) and BPF maps
# (in-kernel key/value tables) instead of iptables' linear rule walk.
# Lab 04 covers Cilium and Hubble debugging.
```

---

---

## Task 3 – Saving and Restoring Rules

```bash
# This fresh container has no P02b-1 Service chains; recreate a minimal demo first:
iptables -t nat -N KUBE-SERVICES
iptables -t nat -N KUBE-SVC-DEMO
iptables -t nat -A KUBE-SERVICES -d 10.96.0.10/32 -p tcp --dport 80 -j KUBE-SVC-DEMO
iptables -t nat -A KUBE-SVC-DEMO -p tcp -j DNAT --to-destination 10.244.1.5:8080
iptables -t nat -A OUTPUT -j KUBE-SERVICES

# Export all rules
iptables-save > /tmp/rules.v4
cat /tmp/rules.v4

# Restore (e.g., after reboot; zeroes counters)
iptables-restore < /tmp/rules.v4
# -z = zero-I/O connect test (no data), -v = verbose.
timeout 2 nc -zv 10.96.0.10 80 || true

# Count hits on a rule (-v verbose shows packet/byte counters; column 1 is pkts)
iptables -t nat -L KUBE-SERVICES -v -n | sort -k1 -rn | head -5
# In nat, high pkts = many new connections matched since reset (later packets use conntrack)
```

---

---

## Summary: egress and policy mapping

| Rule / chain | Lab relevance |
|--------------|--------------|
| `POSTROUTING MASQUERADE` | lab01, lab03 egress concepts |
| `FORWARD` rules | lab04 — conceptual iptables NetworkPolicy model; Cilium enforces it with eBPF |

---

## Next

**Next:** Prerequisite 03 – DNS

## Related CKNE labs

Use this model in Lab 01, Lab 03, and the non-Cilium policy comparison in Lab 04.

<!-- advanced:start -->
## Related advanced videos

- Advanced 02: connect() and the TCP three-way handshake, SYN retransmit with doubling delay
- Advanced 13: Socket hash tables (inet_hashtables)
- Advanced 14: The conntrack hash table
- Advanced 23: Probabilistic load balancing in iptables (--probability, kube-proxy chains)
<!-- advanced:end -->

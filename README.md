# 🌐IPv6 RIPng — Interface-Based Routing Between Two Independently-Named Processes

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)](https://www.netacad.com/)
[![Protocol](https://img.shields.io/badge/Routing-RIPng-orange)]()
[![IP Version](https://img.shields.io/badge/IP-IPv6-brightgreen)]()
[![Status](https://img.shields.io/badge/Status-Verified%20%E2%9C%94-success)]()

> A focused two-router lab demonstrating **IPv6 RIP (RIPng)** — and the single configuration difference that makes it fundamentally more resilient than classic IPv4 RIP: routing is enabled on the **interface**, not advertised by **network statement**.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Topology Diagram](#-topology-diagram)
- [IP Addressing Table](#-ip-addressing-table)
- [⭐ The Real Point of This Lab — IPv4 RIP vs IPv6 RIP](#-the-real-point-of-this-lab--ipv4-rip-vs-ipv6-rip)
- [Design Highlights](#-design-highlights)
- [Configuration](#-configuration)
- [Verification](#-verification)
- [Results & Outcomes](#-results--outcomes)
- [Key Learnings](#-key-learnings)
- [Tools Used](#-tools-used)
- [Author](#-author)

---

## 🧭 Overview

This lab connects two routers — **Router0** and **Router1** — over a point-to-point IPv6 link, each with its own LAN behind it. Both routers run **RIPng (RIP for IPv6)**, but deliberately with **two different process names**: `pakistan` on Router0 and `kpk` on Router1. Despite the mismatched names, the two routers still form a full RIP adjacency and exchange routes correctly — because in IPv6 RIP, the process name is only **locally significant**, unlike protocols where naming/AS numbers must match between peers.

The real purpose of this lab, though, is to demonstrate **how differently IPv6 RIP is configured compared to IPv4 RIP** — a difference that has real operational consequences any time a network's addressing changes.

---

## 🗺️ Topology Diagram

![Network topology](images/topology.png)

```
   RIP Process: "pakistan"                          RIP Process: "kpk"

  +-----------+   Gi0/0                    Gi0/0   +-----------+
  |  Router0  |============ 2001::/64 ============|  Router1  |
  +-----------+  2001::1              2001::2      +-----------+
       |                                                  |
    Gi0/1                                              Gi0/1
  B:B:B:B::1/64                                    A:A:A:A::1/64
       |                                                  |
    Switch0                                            Switch1
     /    \                                              /    \
   PC0    PC1                                          PC2    PC3
B:B:B:B::2  B:B:B:B::3                          A:A:A:A::x  A:A:A:A::3
```

---

## 📋 IP Addressing Table

| Router | Interface | Network | Address |
|---------|-------------|--------------------|-------------------|
| Router0 | Gi0/0 (WAN) | `2001::/64` | `2001::1` |
| Router0 | Gi0/1 (LAN) | `B:B:B:B::/64` | `B:B:B:B::1` |
| Router1 | Gi0/0 (WAN) | `2001::/64` | `2001::2` |
| Router1 | Gi0/1 (LAN) | `A:A:A:A::/64` | `A:A:A:A::1` |
| PC0 | — | `B:B:B:B::/64` | `B:B:B:B::2` |
| PC1 | — | `B:B:B:B::/64` | `B:B:B:B::3` |
| PC2 / PC3 | — | `A:A:A:A::/64` | `A:A:A:A::3` |

**RIP process names:** `pakistan` (Router0) ↔ `kpk` (Router1) — different names, still fully adjacent.

---

## ⭐ The Real Point of This Lab — IPv4 RIP vs IPv6 RIP

This is the core concept this project is built to demonstrate.

### In IPv4 RIP:
```cisco
router rip
 network 192.168.1.0
 network 10.0.0.0
```
RIP advertises based on **network statements** — you tell the router *which network(s)* to advertise, and RIP figures out which interfaces fall into those networks. This means:

> 🔴 **If you change an interface's IP address to a different network/subnet, the old `network` statement no longer matches — the interface silently drops out of RIP advertisement until you go back into `router rip` and add a new `network` statement for the new address range.**

That's an easy thing to forget in the middle of a re-addressing project, and it's a classic source of "why did this interface just stop routing?" troubleshooting tickets.

### In IPv6 RIP (RIPng):
```cisco
interface GigabitEthernet0/0
 ipv6 rip pakistan enable
```
RIPng is enabled **directly on the interface itself** — there's no network statement to keep in sync with the interface's address at all.

> 🟢 **This means you can change the interface's IPv6 address to literally anything — a different prefix, a renumbered address, whatever — and RIP keeps advertising and routing through that interface without you touching the RIP configuration at all.** The `ipv6 rip <name> enable` command is bound to the interface, not to whatever address happens to be configured on it.

That's a small configuration change with a real operational payoff: **IPv6 RIP configuration survives IP re-addressing** in a way that IPv4 RIP simply doesn't, without extra admin steps.

---

## ✨ Design Highlights

- 🔹 **Per-interface RIPng activation** — `ipv6 rip <process-name> enable`, no network statements anywhere
- 🔹 **Independently-named RIP processes** on each router (`pakistan` vs `kpk`) — proving the name is locally significant only, unlike protocols that require matching identifiers
- 🔹 **Link-local addressing for next-hop routing** — RIPng route entries point to the neighbor's FE80::/10 link-local address, not its global unicast address
- 🔹 **Zero manual route configuration** — the entire topology converges purely through dynamic RIPng advertisement

---

## ⚙️ Configuration

### Router0 — "pakistan" RIP process
```cisco
interface GigabitEthernet0/0
 ipv6 address 2001::1/64

interface GigabitEthernet0/1
 ipv6 address B:B:B:B::1/64

ipv6 router rip pakistan

interface GigabitEthernet0/0
 ipv6 rip pakistan enable

interface GigabitEthernet0/1
 ipv6 rip pakistan enable
```

### Router1 — "kpk" RIP process
```cisco
interface GigabitEthernet0/0
 ipv6 address 2001::2/64

interface GigabitEthernet0/1
 ipv6 address A:A:A:A::1/64

ipv6 router rip kpk

interface GigabitEthernet0/0
 ipv6 rip kpk enable

interface GigabitEthernet0/1
 ipv6 rip kpk enable
```

> Notice: neither router's RIP configuration mentions the other router's process name or any network prefix — just "enable RIP on this interface."

---

## ✅ Verification

### 1️⃣ IPv6 routing table (Router0) — remote LAN learned via RIP
```
R1#show ipv6 route
R   A:A:A:A::/64 [120/2]
     via FE80::290:21FF:FE89:D01, GigabitEthernet0/0
C   B:B:B:B::/64 [0/0]
     via GigabitEthernet0/1, directly connected
C   2001::/64 [0/0]
     via GigabitEthernet0/0, directly connected
```
Router1's LAN (`A:A:A:A::/64`) is learned dynamically via RIP with metric `[120/2]` — administrative distance 120 (RIP default), 2 hops — routed via the neighbor's **link-local address**, not its global address.

### 2️⃣ IPv6 protocols confirm interface-based binding
```
R1#show ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "ND"
IPv6 Routing Protocol is "rip pakistan"
  Interfaces:
    GigabitEthernet0/0
    GigabitEthernet0/1
  Redistribution:
    None
```
RIP is explicitly listed as running on **interfaces**, not tied to any advertised network range — exactly the design difference this lab highlights.

### 3️⃣ IPv6 neighbor table — link-local adjacency confirmed
```
R1#show ipv6 neighbors
IPv6 Address                             Age  Link-layer Addr    State  Interface
B:B:B:B::2                                7    0002.1760.D5B4    REACH  Gig0/1
B:B:B:B::3                                7    00D0.586B.3950    REACH  Gig0/1
FE80::290:21FF:FE89:D01                   15   0090.2189.0D01    REACH  Gig0/0
```

### 4️⃣ End-to-end reachability — Router0 CLI ping to remote LAN
```
R1#ping B:B:B:B::3
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

### 5️⃣ End-to-end reachability — PC1 pinging across the RIP-routed link
```
C:\>ping b:b:b:b::3
Reply from B:B:B:B::3: bytes=32 time=3ms TTL=128   (4/4 received, 0% loss)

C:\>ping b:b:b:b::2
Reply from B:B:B:B::2: bytes=32 time<1ms TTL=128   (4/4 received, 0% loss)
```

---

## 🎯 Results & Outcomes

| Test | Expected | Result |
|------|-----------|--------|
| RIPng adjacency (mismatched process names) | Neighbor forms despite different names | ✅ Passed |
| Remote LAN prefix learned via RIP | Visible in routing table, correct metric | ✅ Passed |
| RIP bound to interface, not network | Confirmed via `show ipv6 protocols` | ✅ Passed |
| Link-local next-hop routing | Confirmed via routing table and neighbor table | ✅ Passed |
| End-to-end ping across RIP-learned route | 0% packet loss | ✅ Passed |

**Bottom line:** A fully converged two-router IPv6 network running RIPng, proving that IPv6 RIP's interface-based activation model is both functionally simpler and operationally more resilient than IPv4 RIP's network-statement model — especially in environments where IP addressing changes over time.

---

## 📚 Key Learnings

- **IPv6 RIP is enabled per-interface, not per-network** — `ipv6 rip <name> enable` under the interface itself replaces IPv4 RIP's `network` statement entirely
- This means **re-addressing an interface in IPv6 RIP never requires touching the RIP configuration again** — a real operational advantage over IPv4 RIP, where a `network` statement can quietly fall out of sync with a re-addressed interface
- **RIPng process names are only locally significant** — two routers can run RIP under completely different process names and still form a full adjacency and exchange routes, since the name doesn't need to match between peers (unlike, say, EIGRP autonomous system numbers)
- RIPng uses **link-local addresses (FE80::/10)** for its next-hop routing, not global unicast addresses — this is standard IPv6 behavior across most routing protocols, not just RIP
- `show ipv6 protocols` is the fastest way to confirm exactly which interfaces a given IPv6 routing protocol is bound to

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- IPv6 RIP (RIPng)
- IPv6 Neighbor Discovery (ND)
- Cisco IOS CLI

---

## 📸 Screenshots

**R1 IPv6 route**

![R1 IPv6 route](images/01-r1-ipv6-route.png)

**R1 IP protocols IPv6 route**

![R1 IP protocols IPv6 route](images/02-r1-ip-protocols-ipv6-route.png)

**Ping**

![Ping](images/03-ping.png)

**R1 IP protocols IPv6 route**

![R1 IP protocols IPv6 route](images/04-r1-ip-protocols-ipv6-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA-Certified Network & NOC Engineer | Cisco ID: **CSCO15140445**

🔗 [LinkedIn](https://linkedin.com/in/maazkhanms)
📁 More labs in this series on GitHub

---

⭐ If you found this lab useful, consider starring the repo!

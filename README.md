# Cisco ASAv Firewall Lab — Multi-Zone Network in GNS3

A hands-on network security lab where I built a full multi-zone enterprise-style network inside GNS3 using a Cisco ASAv firewall, three routers, four PCs, and proper extended ACL rules. The topology includes three distinct security zones — Inside (trusted LAN), DMZ (semi-trusted), and Outside (untrusted) — with RIP routing and bidirectional ICMP ACLs verified through live debug traces on the firewall.

📄 Full write-up on Dev.to: [Building a Multi-Zone Firewall Lab with Cisco ASAv in GNS3](https://dev.to/almahmudkhalif/lab-9-building-a-cisco-asa-firewall-lab-in-gns3-inside-dmz-and-outside-zones-with-extended-acls-1ib)

---

## Topology Overview

![Network Topology](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/j4ajbkp4d8k5oj54etca.png)

| Zone | Network | Security Level | Devices |
|------|---------|---------------|---------|
| Inside (trusted LAN) | 192.168.1.0/24 | 100 | PC4, LAN-Switch |
| DMZ (semi-trusted) | 192.168.20.0/24 | 50 | PC3, DMZ-Switch |
| Outside (untrusted) | 192.168.10.0/24, 192.168.30.0/24 | 0 | PC1, PC2, Routers R1–R3 |

---

## Tools & Technologies

- **GNS3** — network simulation platform
- **Cisco ASAv 9.9.2** — virtual firewall (QEMU-based)
- **Cisco IOS Routers** — R1, R2, R3
- **VPCS** — virtual PCs for endpoint simulation
- **RIPv2** — dynamic routing protocol
- **Extended ACLs** — per-interface, per-direction ICMP rules

---

## What This Lab Covers

- Importing and configuring Cisco ASAv inside GNS3
- Assigning security zones with `nameif` and security levels (0 / 50 / 100)
- Configuring three Cisco IOS routers with RIPv2
- Enabling RIP on the ASA firewall for full dynamic routing
- Writing extended ACL rules for bidirectional ICMP across all zones
- Verifying with ping tests and `debug icmp trace` on the firewall

---

## Step 1 — PC IP Configuration

Each VPCS node is assigned a static IP, mask, and gateway matching its zone.

![PC1 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/gmq6yj3cgcd7i3cc6gvw.png)
![PC2 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/guacsqjvdbw4mfcq6yws.png)
![PC3 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/40lc3ztjen5ld5ovwdqo.png)
![PC4 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/t5rqvloy0jquduum914a.png)

---

## Step 2 — Router Configuration (R1, R2, R3)

All three routers are configured with interface IPs and RIPv2.

**R1:**
```bash
interface f0/0
 ip address 1.1.1.1 255.255.255.0
 no shutdown

interface f1/0
 ip address 3.3.3.1 255.255.255.0
 no shutdown

interface f2/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown

router rip
 version 2
 no auto-summary
 network 1.1.1.0
 network 3.3.3.0
 network 192.168.10.0
```

![R1 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/uxbjlob71p96zbooijun.png)
![R1 RIP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/4ou0w96dj28p4n1v4sx9.png)

**R2:**
```bash
interface f0/0
 ip address 1.1.1.2 255.255.255.0
 no shutdown

interface f1/0
 ip address 2.2.2.1 255.255.255.0
 no shutdown

interface f2/0
 ip address 192.168.40.1 255.255.255.0
 no shutdown

router rip
 version 2
 no auto-summary
 network 1.1.1.0
 network 2.2.2.0
 network 192.168.40.0
```

![R2 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/c01yr5l2pglyrtd7kg3w.png)
![R2 RIP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/mz8ht0vizwgfr6gic221.png)

**R3:**
```bash
interface f0/0
 ip address 2.2.2.2 255.255.255.0
 no shutdown

interface f1/0
 ip address 3.3.3.2 255.255.255.0
 no shutdown

interface f2/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown

router rip
 version 2
 no auto-summary
 network 2.2.2.0
 network 3.3.3.0
 network 192.168.30.0
```

![R3 Configuration](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/rf7o88nna0kjiafppxab.png)
![R3 RIP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ihgocw0nqyhgwuqm0p3b.png)

---

## Step 3 — ASA Firewall Configuration

Three interfaces configured with zone names and security levels.

```bash
interface gigabitEthernet 0/0
 nameif inside
 security-level 100
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface gigabitEthernet 0/1
 nameif dmz
 security-level 50
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface gigabitEthernet 0/2
 nameif outside
 security-level 0
 ip address 192.168.40.2 255.255.255.0
 no shutdown
```

![ASA nameif](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/x21itjittpbsj41qtevt.png)
![ASA IPs](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/x9z7vhbo9meug3k1adsq.png)
![ASA RIP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/0otyyslv2v1t7wdbnxqw.png)

---

## Step 4 — Extended ACL Rules

Bidirectional ICMP rules applied to all three interfaces.

```bash
access-list INSIDE_ACCESS_IN extended permit icmp any any
access-list INSIDE_ACCESS_OUT extended permit icmp any any
access-group INSIDE_ACCESS_IN in interface inside
access-group INSIDE_ACCESS_OUT out interface inside

access-list DMZ_ACCESS_IN extended permit icmp any any
access-list DMZ_ACCESS_OUT extended permit icmp any any
access-group DMZ_ACCESS_IN in interface dmz
access-group DMZ_ACCESS_OUT out interface dmz

access-list OUTSIDE_ACCESS_IN extended permit icmp any any
access-list OUTSIDE_ACCESS_OUT extended permit icmp any any
access-group OUTSIDE_ACCESS_IN in interface outside
access-group OUTSIDE_ACCESS_OUT out interface outside
```

![ACL List](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/i05gxwcmdj2gdnir5tj4.png)

---

## Step 5 — Verification

**Ping Tests:**

![PC1 to PC2 ping](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/6aev1my5ovkkzenuncuw.png)
![PC4 to PC3 ping](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/w6qjoa2z1mid5bo3whlo.png)

**ICMP Debug Trace on ASA:**

```bash
ciscoasa# debug icmp trace
```

![Debug Trace 1](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9mc60ypbudkg82adwui7.png)
![Debug Trace 2](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9vutcb7r72q91g7z90dj.png)
![Debug Trace 3](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/jlxndalvfam01688lhdj.png)
![Debug Trace 4](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/1hr6vzjdswg3yrlv40gy.png)

---

## Verification Checklist

| Check | Command | Expected Result |
|---|---|---|
| Firewall zones | `show nameif` | inside/100, dmz/50, outside/0 |
| Firewall IPs | `show ip` | All three interfaces with correct IPs |
| Router routes | `show ip route` | RIP routes (R) to all networks |
| Router interfaces | `show ip int br` | All interfaces up/up |
| PC addresses | `show ip` (VPCS) | Correct IP/MASK/GATEWAY |
| ACL rules | `show access-list` | All 6 ACLs with permit icmp entries |
| Ping inside→dmz | `ping 192.168.20.15` from PC4 | 5/5 success |
| Ping outside→outside | `ping 192.168.10.5` from PC1 | 5/5 success |
| Debug trace | `debug icmp trace` on ASA | Paired request/reply lines |

---

## Key Takeaways

- The ASA security level model controls default traffic flow — high to low is allowed, low to high is blocked
- `nameif` must be set before an interface participates in any security policy
- Both `_IN` and `_OUT` ACLs are required per interface for full bidirectional ICMP
- `debug icmp trace` gives real-time visibility into exactly what the firewall is doing with each packet
- `write memory` after every config change — or it's gone after reboot

---

## 🌐 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/almahmudkhalif/)
[![Dev.to](https://img.shields.io/badge/Dev.to-Articles-black?logo=devdotto)](https://dev.to/almahmudkhalif/)

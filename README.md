# FAST-NUCES Campus Network Simulation

Design, configuration, and validation of a fault-tolerant 12-zone campus network for FAST-NUCES Islamabad in Cisco Packet Tracer 9.0+, completed as the individual Computer Networks semester project (December 2026).

> **Note on scope:** All routing, switching, redundancy, DHCP/DNS, ACL, and NAT/PAT behaviors documented here were configured and validated in Cisco Packet Tracer simulation (`D_i240838.pkt`). The QoS architecture in Section 8 of the technical report is a written design policy only and is not applied or measured in the `.pkt` file.

---

## Project Overview

The network connects **12 functional campus zones** across a two-layer core/access architecture with no separate distribution tier:

- **Core layer:** 3 interconnected core routers (`C1`, `C2`, `C3` — `Router-PT-Empty`, each fitted with 10 × `PT-ROUTER-NM-1CGE` GigabitEthernet modules) connected in a full triangle (`C1–C2`, `C1–C3`, `C2–C3`).
- **Zone / access layer:** 24 zone routers (`Cisco 2911`, 2 per zone: `ZONE-R1` and `ZONE-R2`), 24 access switches (`Cisco 2960`, 2 per zone trunked together), and 48 simulated campus end devices (2 per switch: PCs, laptops, and servers).
- **Simulated external network:** `ISP` router and `EXT-SRV` (`172.16.31.192/26` block) linked to edge router `DC-R1` (`G0/2`).
- **Address allocation:** Single assigned campus block `10.31.192.0/18` (roll number `24I-0838`, serial `192`), subnetted via Variable Length Subnet Masking (VLSM) across `10.31.192.0` – `10.31.199.235`.

![Complete Packet Tracer Topology](docs/images/topology.png)
*Complete 12-zone, 3-core Packet Tracer topology (`D_i240838.pkt`) with simulated ISP and external server.*

---

## Architecture & Routing Design

### Multi-Protocol Routing & Dual-Core Homing

Every zone is dual-homed as a stub network (`passive-interface` on LAN `G0/0`, except `DC-R1`/`DC-R2` which peer over OSPF on the Data Center LAN). Each zone's two routers (`R1` and `R2`) uplink to two different core routers so that no single core failure isolates any zone:

| Routing Domain | Zones Assigned | Core Pair | Design Rationale |
| --- | --- | --- | --- |
| **OSPF Area 0** | Security (`SEC`), Medical (`MED`), Data Center (`DC`), Network Management (`NM`) | `C1`, `C3` (plus core triangle `C1–C2–C3`) | Critical/shared infrastructure runs natively on the backbone protocol without relying on redistribution to reach each other. |
| **EIGRP AS 100** | Academic (`ACA`), Research (`RES`), Faculty (`FAC`), Administration (`ADM`) | `C1`, `C2` | Staff/departmental networks benefiting from fast EIGRP convergence on stub zones. |
| **RIPv2** | Student & Hostel (`STU`), Guest (`GST`), Computing Labs (`LAB`), Library (`LIB`) | `C2`, `C3` | Single-hop stub user networks where RIPv2's 15-hop limit and slower timers are non-limiting. |

### Route Redistribution & Loop Control

Mutual route redistribution is configured at the cores (`C1`: OSPF ↔ EIGRP; `C2`: OSPF ↔ EIGRP ↔ RIPv2; `C3`: OSPF ↔ RIPv2). Routing loops across the two-point redistribution boundaries are prevented through four mechanisms:

1. **Stub zone isolation:** Zone routers run `passive-interface` on their LAN facing hosts and only peer with their single upstream core (except `DC` routers peering within OSPF area 0), preventing transit loops through zones.
2. **Administrative distance ordering:** EIGRP internal (`90`) < RIP on cores (`100`) < OSPF (`110`) < EIGRP external (`170`).
3. **RIP distance override (`distance 100`):** Lowered from default `120` to `100` on `C2` and `C3` so cores prefer native RIP routes from their attached zones over redistributed OSPF copies (`110`) from the peer core.
4. **Fixed seed metrics:** Redistributed routes enter RIP at `metric 3` and EIGRP with `metric 100000 10 255 1 1500`.

> *Known design trade-off:* Loop prevention relies on stub-zone topology and administrative distance rather than route-maps/route-tags; adding multi-homing or transit between zones later would require tag-based filtering.

![Core C3 Routing Table](docs/images/core-routing-tables.png)
*`C3>show ip route` showing native RIP (`[100/1]`), native OSPF (`[110/2]`), and redistributed OSPF external (`O E2`, `[110/20]`) routes across 39 subnets.*

---

## VLSM Addressing Plan

VLSM sizing was computed largest-first from `10.31.192.0/18` (handwritten derivations in Appendix A of the technical report), leaving zero overlaps:

| Zone | VLAN | Protocol | Target Hosts | Subnet / Prefix | Usable Range Size | HSRP Virtual IP | `R1` / `R2` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Student & Hostel (`STU`) | 10 | RIPv2 | 345 | `10.31.192.0/23` | 510 | `10.31.192.1` | `.2` / `.3` |
| Academic Block (`ACA`) | 20 | EIGRP | 208 | `10.31.194.0/24` | 254 | `10.31.194.1` | `.2` / `.3` |
| Guest (`GST`) | 30 | RIPv2 | 186 | `10.31.195.0/24` | 254 | `10.31.195.1` | `.2` / `.3` |
| Computing Labs (`LAB`) | 40 | RIPv2 | 175 | `10.31.196.0/24` | 254 | `10.31.196.1` | `.2` / `.3` |
| Research (`RES`) | 50 | EIGRP | 92 | `10.31.197.0/25` | 126 | `10.31.197.1` | `.2` / `.3` |
| Faculty (`FAC`) | 60 | EIGRP | 70 | `10.31.197.128/25` | 126 | `10.31.197.129` | `.130` / `.131` |
| Security (`SEC`) | 70 | OSPF | 67 | `10.31.198.0/25` | 126 | `10.31.198.1` | `.2` / `.3` |
| Library (`LIB`) | 80 | RIPv2 | 59 | `10.31.198.128/26` | 62 | `10.31.198.129` | `.130` / `.131` |
| Administration (`ADM`) | 90 | EIGRP | 49 | `10.31.198.192/26` | 62 | `10.31.198.193` | `.194` / `.195` |
| Medical Center (`MED`) | 100 | OSPF | 40 | `10.31.199.0/26` | 62 | `10.31.199.1` | `.2` / `.3` |
| Data Center (`DC`) | 110 | OSPF | 24 | `10.31.199.64/27` | 30 | `10.31.199.65` | `.66` / `.67` |
| Network Management (`NM`) | 120 | OSPF | 20 | `10.31.199.96/27` | 30 | `10.31.199.97` | `.98` / `.99` |

- **Point-to-point links:** 27 `/30` links (3 core-to-core + 24 zone uplinks) allocated contiguously from `10.31.199.128/30` through `10.31.199.232/30`.
- **External simulation block (`172.16.31.192/26`):** `172.16.31.192/29` for `ISP G0/1` (`.193`) and `EXT-SRV` (`.194`); `172.16.31.200/30` for the edge link between `ISP G0/0` (`.201`) and `DC-R1 G0/2` (`.202`).

---

## Redundancy, Services, Security & NAT/PAT

### Gateway Redundancy (HSRP)
Every zone runs **HSRP Group 1** on `G0/0` across `ZONE-R1` (`priority 105`, `preempt`) and `ZONE-R2` (`priority 100`, `preempt`), both tracking their respective `G0/1` core uplinks (`standby 1 track GigabitEthernet0/1`) so gateway ownership fails over automatically on uplink or router failure.

![HSRP State on STU-R1 and STU-R2](docs/images/hsrp-state.png)
*HSRP verification on the Student zone router pair (`Active: 10.31.192.2`, `Standby: 10.31.192.3`, `Virtual IP: 10.31.192.1`).*

### Campus Services
- **DHCP & DNS (`DNS-DHCP-SRV`, `10.31.199.70`):** Centralized in the Data Center; all zone routers forward broadcasts via `ip helper-address 10.31.199.70`. Resolves `www.fast.edu` (`10.31.199.71` on `WEB-SRV`).
- **Additional Servers:** `MAIL-SRV` (`10.31.199.72`), `LIB-SRV` (`10.31.198.140`), `ACA-SRV` (`10.31.194.5`), `RES-SRV` (`10.31.197.5`), and `MGMT-HOST` (`10.31.199.100`).

### Access Control Lists (ACLs)
Extended ACLs are deployed on the LAN interfaces (`G0/0`) of **both** routers in each restricted zone so policy enforcement persists across HSRP failover:

- **`GUEST-POLICY` (`in` on `GST-R1/R2 G0/0`):** Permits DHCP (`UDP 67`), DNS (`UDP 53` to `10.31.199.70` only), HSRP (`224.0.0.2 UDP 1985`), and local Guest subnet traffic; denies all other `10.0.0.0/8` campus destinations; permits external traffic.
- **`STUDENT-POLICY` (`in` on `STU-R1/R2` and `LAB-R1/R2 G0/0`):** Denies traffic to Administration (`10.31.198.192/26`) while permitting academic, library, DNS/DHCP, and external access.
- **`SEC-PROTECT` & `MED-PROTECT` (`out` on `SEC-R1/R2` and `MED-R1/R2 G0/0`):** Restricts inbound initiation to `MGMT-HOST` (`10.31.199.100` ICMP/TCP) and `DNS-DHCP-SRV` (`10.31.199.70` UDP replies), denying all other traffic.

![STUDENT-POLICY ACL Hit Counts](docs/images/acl-student-policy.png)
*`STU-R1#show access-lists` showing `STUDENT-POLICY` match counters (`4` denied Administration attempts, `391` permitted flows).*

### NAT / PAT (`DC-R1`)
Because all 10 GigabitEthernet slots on `C1–C3` are occupied, `DC-R1` serves as the campus edge router (`G0/0` and `G0/1` inside, `G0/2` outside at `172.16.31.202/30`). Standard `access-list 1` translates permitted zones (explicitly excluding `Security` and `Medical`) via `ip nat inside source list 1 interface GigabitEthernet0/2 overload`, with default route `0.0.0.0/0` advertised into OSPF via `default-information originate`.

![PAT Translation Table on DC-R1](docs/images/nat-translations.png)
*`DC-R1#show ip nat translation` showing `STU` (`10.31.192.16`) and `LAB` (`10.31.196.12`) hosts overloaded onto `172.16.31.202`.*

---

## Validation & Failure Testing

All tests were executed in Cisco Packet Tracer simulation (`D_i240838.pkt`) with baseline state restored between failure scenarios:

- **Cross-protocol connectivity (`C1`–`C8`):** Verified `RIPv2 ↔ EIGRP`, `EIGRP ↔ OSPF`, and `OSPF ↔ RIPv2` reachability (`ping`/`tracert`) and `www.fast.edu` DNS resolution from `GST-PC2` and `SEC-PC1`.
- **Debugging & fix during build:** Initial inter-zone router pings (`LIB-R1` → `ADM-R1/R2`, `LAB-R1` → `GST-R2`) failed in one direction because `C3`'s `router rip` process lacked `redistribute ospf 1 metric 3`; adding the command and saving (`write memory`) resolved the asymmetry.
- **ACL verification (`A1`–`A11`):** Confirmed students/labs reach `LIB-SRV` and are blocked from Administration; Faculty reaches Administration; Guests resolve `www.fast.edu` over UDP 53 while pings to `10.31.199.70` and `10.31.198.140` are denied; only `MGMT-HOST` can reach `SEC` and `MED` hosts.
- **Failure & recovery tests (`F1`–`F4`):**
  - `F1`: Shutting `STU-R1 G0/1` rerouted `STU-PC1 → ACA-SRV` via `STU-R2 → C3 → C1`.
  - `F2`: Powering off `ACA-R1` triggered HSRP failover to `ACA-R2`, restoring `ACA-PC1 → DNS-DHCP-SRV` connectivity after 3 timeouts.
  - `F3`: Shutting down all ports on core `C2` caused `C1` to drop `2.2.2.2` and reach RIP zones via `C3`; `NM-PC1 → ACA-SRV` (4/4 replies) and `STU-PC1 → ACA-SRV` / `LIB-SRV` continued working, and `C2` rejoined as `FULL` OSPF neighbor upon restoration.
  - `F4`: During `STU-R1 G0/1` failover, `STU-R2` became HSRP Active and enforced `STUDENT-POLICY` against Administration (`4` matches logged on `STU-R2`).

| C3 Redistribution Fix | Failover with Core C2 Down (`NM-PC1 → ACA-SRV`) |
| :---: | :---: |
| ![C3 Fix](docs/images/c3-redistribution-fix.png) | ![Core C2 Failover](docs/images/failover-core-c2-down.png) |

---

## Known Limitations

- **Single points of failure:** End-device NICs/cables, individual access switches (`S1`/`S2` affect their 2 attached hosts), the inter-switch trunk link, single `DNS-DHCP-SRV` (new leases/lookups fail if down), and the single edge router `DC-R1` / `ISP` link (external access and stateful PAT translations do not survive `DC-R1` failure).
- **Double-failure boundary:** Dual simultaneous failures (e.g., both uplinks of a single zone) are not covered.
- **QoS policy:** Ranked 12-zone DSCP/queueing design (`EF` Medical → `AF41` Security → `CS6` NM → `AF31` DC/ADM → `AF21` Faculty/Research/Academic → `Default` Labs/Library/Student → `CS1` Guest) is documented on paper only and not configured in the `.pkt` file.

---

## Project Structure

```text
cnet_final/
├── D_i240838.pkt                 # Final Cisco Packet Tracer 9.0+ simulation file
├── D_i240838.bak                 # Packet Tracer automatic backup (ignored in git)
├── D_24I-0838 (1).docx           # Full technical report (architecture, configs, test evidence, handwritten VLSM Appendix A)
├── docs/
│   └── images/                   # Extracted Packet Tracer topology & verification screenshots
│       ├── topology.png
│       ├── hsrp-state.png
│       ├── core-routing-tables.png
│       ├── acl-student-policy.png
│       ├── nat-translations.png
│       ├── failover-core-c2-down.png
│       └── c3-redistribution-fix.png
├── .gitignore
└── README.md
```

---

## How to Open & Inspect

1. Install **Cisco Packet Tracer 9.0.0** or later.
2. Open `D_i240838.pkt`.
3. Inspect device CLI configurations (`show running-config`, `show ip route`, `show standby brief`, `show access-lists`, `show ip nat translation`) or reproduce connectivity and failover tests from `D_24I-0838 (1).docx`.

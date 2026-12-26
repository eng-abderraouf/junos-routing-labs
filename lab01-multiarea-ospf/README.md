# Lab 01 · Multi-Area, Multi-Vendor OSPF

*Build it, break it, fix it.*

A four-area OSPF network with two Juniper vMX routers in the backbone and five Cisco IOS routers around them. It includes a conditional default route built with Junos routing policy, an aggregate that prevents a routing loop toward the ISP, filtered redistribution of an external network, and ECMP across the core. Once it was built and verified, I injected four faults and documented each one: symptom, evidence, cause and fix.

![Lab 01 topology](topology.png)

A slide version of this lab is in [slides.pdf](slides.pdf).

## Platform

| Role | Nodes | Software |
|---|---|---|
| Backbone, ABRs | R1, R2 | Juniper vMX, Junos 24.2R1-S2.5 |
| Area routers | R3 (area 10), R4 (area 20), R5 (area 30) | Cisco IOS 15.2 |
| Upstream provider (no OSPF) | ISP | Cisco IOS 15.2 |
| External network (no routing protocol) | CE20 | Cisco IOS 15.2 |

## Addressing

| Link | Subnet | Between | OSPF |
|---|---|---|---|
| L1 | 10.0.0.0/29 | R1 ge-0/0/2 (.1), R2 ge-0/0/2 (.2) | Area 0, broadcast |
| L2 | 10.0.0.8/31 | R1 ge-0/0/1 (.8), R2 ge-0/0/1 (.9) | Area 0, point-to-point |
| L3 | 10.10.0.0/31 | R1 ge-0/0/4 (.0), R3 Fa0/0 (.1) | Area 10, point-to-point |
| L4 | 10.10.0.2/31 | R2 ge-0/0/4 (.2), R3 Fa1/0 (.3) | Area 10, point-to-point |
| L5 | 10.20.0.0/31 | R2 ge-0/0/5 (.0), R4 Fa1/0 (.1) | Area 20, point-to-point |
| L6 | 10.30.0.0/31 | R1 ge-0/0/3 (.0), R5 Fa0/0 (.1) | Area 30, point-to-point |
| LAN10 | 10.10.1.0/24 | R3 Fa2/0 (.1) | Area 10, passive |
| LAN30 | 10.30.99.0/24 | R5 Fa1/0 (.1) | Area 30, passive |
| X1 | 203.0.113.0/30 | R1 ge-0/0/0 (.1), ISP Fa0/0 (.2) | Not in OSPF |
| X2 | 172.16.20.0/30 | R4 Fa0/0 (.1), CE20 Fa0/0 (.2) | Redistributed by R4 |
| Loopbacks | 10.255.0.1–5/32 | R1 to R5 | Router IDs, in each router's own area |

ISP loopbacks: 198.51.100.1/24 (health prefix) and 192.0.2.1/24 (service address). CE20 loopbacks: 172.16.21.1/24, 172.16.22.1/24 and 172.16.23.1/24.

## Design decisions

| Decision | Why |
|---|---|
| Router ID = loopback, set explicitly on every router | IDs stay stable and don't depend on which interface comes up first |
| Point-to-point network type on every /31 link, on both ends | Two-router links need no DR/BDR election and no Type 2 LSA |
| L1 left as a broadcast segment, R1 priority 200 | R1 is DR by configuration, not by boot order |
| Cost 10 on every link and LAN; loopbacks keep their default cost | Predictable metrics that are easy to check by hand |
| R3 connected to both ABRs | Area 10 stays reachable if either L3 or L4 fails |
| Conditional default route on R1 | The network only receives a default while R1 can reach the ISP |
| 10.0.0.0/8 aggregate with a reject next hop on R1 | Traffic to unused internal addresses stops at R1 instead of looping with the ISP |
| One route map (REDIST-CE20) for both connected and static redistribution on R4 | Exactly four external prefixes can enter OSPF, nothing else |
| Load-balance policy exported to the forwarding table on R1 and R2 | Both core links carry traffic, not just one |

## How the conditional default route works

R1 learns the ISP's health prefix as a static route. A Junos generated route for 0.0.0.0/0 exists only while that health route is present, and an OSPF export policy advertises only that generated default.

```
set routing-options static route 198.51.100.0/24 next-hop 203.0.113.2
set routing-options aggregate route 10.0.0.0/8
set routing-options generate route 0.0.0.0/0 policy GEN-DEFAULT
set policy-options policy-statement GEN-DEFAULT term HEALTH from protocol static
set policy-options policy-statement GEN-DEFAULT term HEALTH from route-filter 198.51.100.0/24 exact
set policy-options policy-statement GEN-DEFAULT term HEALTH then accept
set policy-options policy-statement GEN-DEFAULT term REJECT-ALL then reject
set policy-options policy-statement DEFAULT-ROUTE term ADV-DEF-ROUTE from protocol aggregate
set policy-options policy-statement DEFAULT-ROUTE term ADV-DEF-ROUTE from route-filter 0.0.0.0/0 exact
set policy-options policy-statement DEFAULT-ROUTE term ADV-DEF-ROUTE then accept
set policy-options policy-statement DEFAULT-ROUTE term DEFAULT then reject
set protocols ospf export DEFAULT-ROUTE
```

- **GEN-DEFAULT** decides which routes may contribute to the generated default: only the static health route.
- **DEFAULT-ROUTE** decides what OSPF may advertise: only a 0/0 that Junos created as an aggregate or generated route. A static default, if one were ever added, can't be advertised by mistake.
- The **10.0.0.0/8 aggregate** stays on R1 and is never advertised. By longest match it catches traffic to unused 10.x addresses, which would otherwise follow the default to the ISP and come straight back.

## Verification

| Check | Result | Evidence |
|---|---|---|
| Adjacencies | R1 and R2 have 4 Full neighbors each, R3 has 2, R4 and R5 have 1. R1 is DR on L1, R2 is BDR | [01-adjacencies.txt](verification/01-adjacencies.txt) |
| Link-state databases | LSA counts on R1 and R2 match the design; R5's area 30 view is complete | [02-lsdb.txt](verification/02-lsdb.txt) |
| Reachability | R5 has every internal, inter-area and external prefix plus the default; LAN10 reaches LAN30 | [03-reachability.txt](verification/03-reachability.txt) |
| Conditional default | One contributor on R1; with R1's ISP link disabled, R1 flushes its Type 5 LSA and R5 loses the default; it returns when the link comes back | [04-default-route.txt](verification/04-default-route.txt), [screenshot](verification/r1-default-route-extensive.png) |
| Loop prevention | A traceroute to an unused 10.x address loops between R1 and the ISP without the aggregate, and stops at R1 with it | [05-loop-prevention.txt](verification/05-loop-prevention.txt) |
| External routes | Four Type 5 LSAs from R4; CE20 reaches the ISP | [06-external-routes.txt](verification/06-external-routes.txt) |
| ECMP | Two next hops in the forwarding table; traceroute probes cross both core links | [07-ecmp.txt](verification/07-ecmp.txt), [screenshot](verification/r1-forwarding-table-ecmp.png) |

## Troubleshooting

Four faults, injected one at a time. Each one is documented in [troubleshooting.md](troubleshooting.md) with the commands used, the evidence, the cause and the fix.

| # | Fault | Result |
|---|---|---|
| 1 | Export term with no action | R1 kept its default; no other router received it |
| 2 | Leftover static default on R1 | The network lost its default while R1 still reached the ISP |
| 3 | Connected redistribution removed on R4 | CE20's link vanished from OSPF; CE20 lost its path to the ISP |
| 4 | OSPF import policy on R1 | The route disappeared on R1 only; the LSA kept flooding and traffic looped |

## Limits and scope

- The health check only tracks R1's own link to the ISP. A route learned from the ISP (for example over BGP) would make the default follow the ISP's real state.
- OSPF area types (stub, NSSA) and summarization are not part of this lab; all areas are standard.
- Management and security settings (SSH, AAA, NTP, syslog, passwords) are out of scope. Any credentials were removed from the configs before publishing.

## Files

```
lab01-multiarea-ospf/
├── README.md
├── topology.png
├── slides.pdf
├── troubleshooting.md
├── configs/          R1.conf, R2.conf (Junos, set format); R3, R4, R5, ISP, CE20 (IOS running-config)
└── verification/     outputs for each check above
```

## Next

Lab 02: migrating this network from OSPF to IS-IS without an outage.

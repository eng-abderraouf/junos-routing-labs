# Lab 01 troubleshooting: four injected faults

After the lab was built and verified, I broke it on purpose, one fault at a time. For each fault I wrote down the expected symptom first, then collected the evidence, found the cause, fixed it and checked the network was back to normal. All outputs were captured on 2026-12-26.

| # | Fault | What broke |
|---|---|---|
| 1 | Export term with no action | R1 kept its default route, but no other router received it |
| 2 | Leftover static default on R1 | The whole network lost its default, while R1 itself could still reach the ISP |
| 3 | Connected redistribution removed on R4 | CE20's own link disappeared from OSPF, and CE20 lost its path to the ISP |
| 4 | OSPF import policy on R1 | R1 dropped a route, the LSA kept flooding, and traffic looped between R1 and the ISP |

---

## Fault 1: the default route nobody received

**What I changed (R1):**
```
delete policy-options policy-statement DEFAULT-ROUTE term ADV-DEF-ROUTE then accept
commit
```

**Evidence:**
```
root@R1# run show route 0.0.0.0/0 exact

inet.0: 27 destinations, 27 routes (27 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

0.0.0.0/0          *[Aggregate/130] 02:07:30
                    >  to 203.0.113.2 via ge-0/0/0.0

root@R1# run show ospf database external
    OSPF AS SCOPE link state database
 Type       ID               Adv Rtr           Seq      Age  Opt  Cksum  Len
Extern  *0.0.0.0          10.255.0.1       0x80000003  3600  0x22 0x9c09  36
Extern   172.16.20.0      10.255.0.4       0x80000006  1056  0x20 0xf6c8  36
Extern   172.16.21.0      10.255.0.4       0x80000006  1056  0x20 0xfdbd  36
Extern   172.16.22.0      10.255.0.4       0x80000006  1056  0x20 0xf2c7  36
Extern   172.16.23.0      10.255.0.4       0x80000006  1056  0x20 0xe7d1  36

R5#show ip route 0.0.0.0
% Network not in table
```

**Cause:** R1 still had its generated default, but the export term now matched it without taking any action. A term with no action does not stop evaluation, so the route fell through to the next term, `DEFAULT`, which rejects it. R1 flushed its Type 5 LSA (age 3600), and every other router lost the default.

**Fix (R1):**
```
set policy-options policy-statement DEFAULT-ROUTE term ADV-DEF-ROUTE then accept
commit
```
```
R5#show ip route 0.0.0.0
Routing entry for 0.0.0.0/0, supernet
  Known via "ospf 1", distance 110, metric 0, candidate default path, type extern 2, forward metric 10
  Last update from 10.30.0.0 on FastEthernet0/0, 00:00:19 ago
  Routing Descriptor Blocks:
  * 10.30.0.0, from 10.255.0.1, 00:00:19 ago, via FastEthernet0/0
      Route metric is 0, traffic share count is 1
```

**Lesson:** having a route is not the same as advertising it. Check the action of every term, not just the match.

---

## Fault 2: a static default that broke the network

**What I changed (R1):**
```
set routing-options static route 0.0.0.0/0 next-hop 203.0.113.2
commit
```

**Evidence:**
```
root@R1# run show route 0.0.0.0/0 exact

inet.0: 27 destinations, 28 routes (27 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

0.0.0.0/0          *[Static/5] 00:00:00
                    >  to 203.0.113.2 via ge-0/0/0.0
                    [Aggregate/130] 02:37:11
                    >  to 203.0.113.2 via ge-0/0/0.0

root@R1# run show ospf database external
    OSPF AS SCOPE link state database
 Type       ID               Adv Rtr           Seq      Age  Opt  Cksum  Len
Extern   172.16.20.0      10.255.0.4       0x80000007   850  0x20 0xf4c9  36
Extern   172.16.21.0      10.255.0.4       0x80000007   850  0x20 0xfbbe  36
Extern   172.16.22.0      10.255.0.4       0x80000007   850  0x20 0xf0c8  36
Extern   172.16.23.0      10.255.0.4       0x80000007   850  0x20 0xe5d2  36

R5#show ip route 0.0.0.0
% Network not in table
```

**Cause:** the static route (preference 5) beat the generated route (preference 130) and became the active 0/0. Export policies only evaluate the active route, and `DEFAULT-ROUTE` only accepts a 0/0 whose protocol is aggregate, so R1 stopped advertising any default. R1 itself still reached the ISP through the static route, which hides the problem if you only test from R1.

**Fix (R1):**
```
delete routing-options static route 0.0.0.0/0
commit
```
```
R5#show ip route 0.0.0.0
Routing entry for 0.0.0.0/0, supernet
  Known via "ospf 1", distance 110, metric 0, candidate default path, type extern 2, forward metric 10
  Last update from 10.30.0.0 on FastEthernet0/0, 00:00:01 ago
  Routing Descriptor Blocks:
  * 10.30.0.0, from 10.255.0.1, 00:00:01 ago, via FastEthernet0/0
      Route metric is 0, traffic share count is 1
```

**Lesson:** route preference decides which route is active, and only the active route is exported. The `from protocol aggregate` condition guarantees the network never receives a default that isn't tied to the health check, but a stray static default still breaks the design.

---

## Fault 3: the subnet that vanished

**What I changed (R4):**
```
router ospf 1
 no redistribute connected
```

**Evidence:** R1's external LSDB (`show ospf database external`) no longer contains 172.16.20.0:
```
    OSPF AS SCOPE link state database
 Type       ID               Adv Rtr           Seq      Age  Opt  Cksum  Len
Extern  *0.0.0.0          10.255.0.1       0x80000001   420  0x22 0xa007  36
Extern   172.16.21.0      10.255.0.4       0x80000007  1317  0x20 0xfbbe  36
Extern   172.16.22.0      10.255.0.4       0x80000007  1317  0x20 0xf0c8  36
Extern   172.16.23.0      10.255.0.4       0x80000007  1317  0x20 0xe5d2  36
```
```
CE20#ping 192.0.2.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.0.2.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

**Cause:** 172.16.20.0/30, the link between R4 and CE20, is a connected route on R4, not a static one, so it only enters OSPF through connected redistribution. Without it, the ISP's replies to CE20 (sourced from 172.16.20.2) reached R1, but R1 had no route back to CE20's link.

**Fix (R4):**
```
router ospf 1
 redistribute connected subnets route-map REDIST-CE20
```
```
root@R1# run show ospf database external
    OSPF AS SCOPE link state database
 Type       ID               Adv Rtr           Seq      Age  Opt  Cksum  Len
Extern  *0.0.0.0          10.255.0.1       0x80000001  1218  0x22 0xa007  36
Extern   172.16.20.0      10.255.0.4       0x80000001   225  0x20 0x1c3   36
Extern   172.16.21.0      10.255.0.4       0x80000008   133  0x20 0xf9bf  36
Extern   172.16.22.0      10.255.0.4       0x80000008   133  0x20 0xeec9  36
Extern   172.16.23.0      10.255.0.4       0x80000008   133  0x20 0xe3d3  36

CE20#ping 192.0.2.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.0.2.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 24/29/36 ms
```

**Lesson:** a ping can fail on the return path. Check that every subnet the traffic comes *from* is routable too.

---

## Fault 4: a filter that created a loop

**What I changed (R1):**
```
set policy-options policy-statement TEST term BLOCK from route-filter 172.16.23.0/24 exact
set policy-options policy-statement TEST term BLOCK then reject
set protocols ospf import TEST
commit
```

**Evidence:**
```
root@R1# run show route 172.16.23.0/24 exact

[edit]
root@R1# run show ospf database external
    OSPF AS SCOPE link state database
 Type       ID               Adv Rtr           Seq      Age  Opt  Cksum  Len
Extern  *0.0.0.0          10.255.0.1       0x80000001  1817  0x22 0xa007  36
Extern   172.16.20.0      10.255.0.4       0x80000001   824  0x20 0x1c3   36
Extern   172.16.21.0      10.255.0.4       0x80000008   732  0x20 0xf9bf  36
Extern   172.16.22.0      10.255.0.4       0x80000008   732  0x20 0xeec9  36
Extern   172.16.23.0      10.255.0.4       0x80000008   732  0x20 0xe3d3  36

R5#traceroute 172.16.23.1
Type escape sequence to abort.
Tracing the route to 172.16.23.1
VRF info: (vrf in name/id, vrf out name/id)
  1 10.30.0.0 16 msec 4 msec 8 msec
  2 203.0.113.2 20 msec 8 msec 8 msec
  3 203.0.113.1 56 msec 16 msec 36 msec
  4 203.0.113.2 32 msec 20 msec 24 msec
  5 203.0.113.1 28 msec 20 msec 20 msec
  6 203.0.113.2 28 msec 64 msec 76 msec
  7 203.0.113.1 336 msec 44 msec 44 msec
  8 203.0.113.2 40 msec 56 msec 60 msec
  9 203.0.113.1 52 msec 44 msec 40 msec
 10 203.0.113.2 56 msec 68 msec 60 msec
 11 203.0.113.1 56 msec 60 msec 76 msec
 12 203.0.113.2 72 msec 68 msec 64 msec
 13 203.0.113.1 68 msec 76 msec 164 msec
 14 203.0.113.2 108 msec 72 msec 72 msec
 15 203.0.113.1 76 msec 84 msec 80 msec
 16 203.0.113.2 88 msec 88 msec 84 msec
 17 203.0.113.1 84 msec 92 msec 420 msec
 18 203.0.113.2 96 msec 96 msec 100 msec
 19 203.0.113.1 172 msec 112 msec 144 msec
 20 203.0.113.2 744 msec 120 msec 116 msec
 21 203.0.113.1 112 msec 640 msec 708 msec
 22 203.0.113.2 124 msec 188 msec 328 msec
 23 203.0.113.1 140 msec 124 msec 124 msec
 24 203.0.113.2 132 msec 136 msec 132 msec
 25 203.0.113.1 140 msec 560 msec 140 msec
 26 203.0.113.2 140 msec 156 msec 176 msec
 27 203.0.113.1 164 msec 204 msec 212 msec
 28 203.0.113.2 204 msec 140 msec 164 msec
 29 203.0.113.1 520 msec 152 msec 152 msec
 30 203.0.113.2 168 msec 156 msec 156 msec
```

**Cause:** an OSPF import policy on Junos only changes what the router installs in its own routing table. R1 dropped 172.16.23.0/24, but the Type 5 LSA from R4 kept flooding, so R5 still sent the traffic to R1. R1 had no specific route left, followed its default to the ISP, and the ISP's static route for 172.16.20.0/22 sent the packet straight back to R1.

**Fix (R1):**
```
delete protocols ospf import TEST
delete policy-options policy-statement TEST
commit
```
```
R5#traceroute 172.16.23.1
Type escape sequence to abort.
Tracing the route to 172.16.23.1
VRF info: (vrf in name/id, vrf out name/id)
  1 10.30.0.0 4 msec 12 msec 12 msec
  2 10.0.0.9 8 msec
    10.0.0.2 16 msec
    10.0.0.9 136 msec
  3 10.20.0.1 40 msec 20 msec 20 msec
  4 172.16.20.2 44 msec 40 msec *
```

**Lesson:** in a link-state protocol, filtering one router's routing table does not stop the LSA. If no router should use a prefix, filter it where it enters OSPF (here, on R4).

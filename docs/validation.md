# Validation

Captured on the running lab, on IOSv 15.9(3)M10. Outputs are shortened.

## 1. LDP is synchronized with OSPF

```text
P1#show mpls ldp igp sync
    GigabitEthernet0/0:
        LDP configured; LDP-IGP Synchronization enabled.
        Sync status: sync achieved; peer reachable.
        Peer LDP Ident: 100.3.3.3:0
        IGP enabled: OSPF 1
```

## 2. The route reflector serves the three PE routers

```text
RR1#show ip bgp vpnv4 all summary
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
100.1.1.1       4          100      34      35        9    0    0 00:26:53        2
100.4.4.4       4          100      32      53        9    0    0 00:25:02        2
100.5.5.5       4          100      32      37        9    0    0 00:24:59        4
```

It announces its links with the maximum cost, and its loopback, a stub network, with a normal one:

```text
RR1#show ip ospf database router self-originate
    Link connected to: a Stub Network
       TOS 0 Metrics: 1
    Link connected to: a Transit Network
       TOS 0 Metrics: 65535
    Link connected to: a Transit Network
       TOS 0 Metrics: 65535
```

## 3. PROD has the routes of the four sites

```text
PE2#show ip bgp vpnv4 vrf PROD
     Network          Next Hop            Metric LocPrf Weight Path
Route Distinguisher: 123:123 (default for vrf PROD)
 *>i  200.1.1.1/32     100.1.1.1                0    100      0 10 ?
 *>   200.2.2.2/32     10.0.20.2                0             0 20 ?
 *>i  200.3.3.3/32     100.5.5.5                0    100      0 30 ?
 *>i  200.4.4.4/32     100.5.5.5                0    100      0 30 ?
```

## 4. Leaking inside PE3

`PROD` and `TEST` are on the same PE, so the route points directly to the other VRF. `TEST` has no route to `CE1`:

```text
PE3#show ip route vrf TEST bgp
B        10.0.20.0/24 [200/0] via 100.4.4.4, 00:05:33
B        10.0.30.0/24 [20/0] via 10.0.30.2 (PROD), 00:05:32
B        200.2.2.2 [200/0] via 100.4.4.4, 00:05:33
B        200.3.3.3 [20/0] via 10.0.30.2 (PROD), 00:05:32
B        200.4.4.4 [20/0] via 10.0.40.2, 00:05:33
```

## 5. Two labels in the core

From `CE3` to `CE2`. Label 23 leads to `PE2`, label 27 to `CE2`. `P2` removes label 23, so `PE2` receives only label 27:

```text
CE3#traceroute 200.2.2.2 source Loopback0
  1 10.0.30.1 8 msec
  2 3.3.3.2 [MPLS: Labels 23/27 Exp 0] 8 msec
  3 10.0.20.1 [AS 20] [MPLS: Label 27 Exp 0] 8 msec
  4 10.0.20.2 [AS 20] 9 msec
```

## 6. Ping tests

Between the CE loopbacks:

| Test | VRFs | Result |
|---|---|---|
| `CE2` pings `CE3` | `PROD` to `PROD` | 5 of 5 |
| `CE1` pings `CE2` and `CE3` | `HOMOL` to `PROD` | 5 of 5 each |
| `CE4` pings `CE2` and `CE3` | `TEST` to `PROD` | 5 of 5 each |
| `CE1` pings `CE4` | `HOMOL` to `TEST` | No reply, as intended |

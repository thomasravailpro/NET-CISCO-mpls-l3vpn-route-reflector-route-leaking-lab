# Build guide

The complete files are in [`configs/`](../configs/). All values are in the [IP plan](ip-plan.md).

## 1. OSPF in the core

On the PE, P and RR routers, on the loopback and on each core link. On `PE1`:

```text
interface Loopback0
 ip address 100.1.1.1 255.255.255.255
 ip ospf 1 area 0
!
interface GigabitEthernet0/1
 ip address 1.1.1.1 255.255.255.0
 ip ospf 1 area 0
 no shutdown
!
router ospf 1
 router-id 100.1.1.1
```

**Check:** `show ip ospf neighbor` shows `FULL` on each link, and the loopbacks ping each other.

## 2. LDP

On the same routers:

```text
mpls label protocol ldp
mpls ldp router-id Loopback0
!
router ospf 1
 mpls ldp autoconfig
 mpls ldp sync
```

**Check:** `show mpls ldp neighbor` shows `Oper`, and `show mpls ldp igp sync` shows `sync achieved`.

## 3. Route reflector

On `RR1`, with the same `neighbor` lines for `PE2` (`100.4.4.4`) and `PE3` (`100.5.5.5`):

```text
router ospf 1
 max-metric router-lsa
!
router bgp 100
 neighbor 100.1.1.1 remote-as 100
 neighbor 100.1.1.1 update-source Loopback0
 !
 address-family vpnv4
  neighbor 100.1.1.1 activate
  neighbor 100.1.1.1 send-community extended
  neighbor 100.1.1.1 route-reflector-client
```

On each PE:

```text
router bgp 100
 neighbor 100.6.6.6 remote-as 100
 neighbor 100.6.6.6 update-source Loopback0
 !
 address-family vpnv4
  neighbor 100.6.6.6 activate
  neighbor 100.6.6.6 send-community extended
```

**Check:** `show ip bgp vpnv4 all summary` on `RR1` shows the three PE routers with a number in the last column.

## 4. VRFs

On `PE3`. `PE1` and `PE2` follow the same model with their own VRF.

```text
ip vrf PROD
 rd 123:123
 route-target export 123:123
 route-target import 123:123
!
ip vrf TEST
 rd 456:456
 route-target export 456:456
 route-target import 456:456
!
interface GigabitEthernet0/0
 ip vrf forwarding PROD
 ip address 10.0.30.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/2
 ip vrf forwarding TEST
 ip address 10.0.40.1 255.255.255.0
 no shutdown
```

Enter `ip vrf forwarding` before the address, because it removes the address already configured.

## 5. eBGP with the CE routers

On `CE3`:

```text
router bgp 30
 redistribute connected
 neighbor 10.0.30.1 remote-as 100
```

On `PE3`. The other PE routers do not need `as-override`, because only `CE3` and `CE4` share an AS.

```text
router bgp 100
 address-family ipv4 vrf PROD
  neighbor 10.0.30.2 remote-as 30
  neighbor 10.0.30.2 activate
  neighbor 10.0.30.2 as-override
 !
 address-family ipv4 vrf TEST
  neighbor 10.0.40.2 remote-as 30
  neighbor 10.0.40.2 activate
  neighbor 10.0.40.2 as-override
```

**Check:** `CE2` pings `CE3`, `ping 200.3.3.3 source Loopback0`. At this stage, the VRFs do not reach each other.

## 6. Route leaking

On `PE1`:

```text
ip vrf HOMOL
 route-target import 123:123
```

On `PE2` and `PE3`:

```text
ip vrf PROD
 route-target import 999:999
 route-target import 456:456
```

On `PE3`:

```text
ip vrf TEST
 route-target import 123:123
```

If `PE2` does not have these imports, `CE1` and `CE4` receive the route to `CE2`, but their pings fail because `CE2` has no return route.

**Check:** `show ip route vrf PROD` on `PE2` and `PE3` shows the routes of the four sites.

## 7. Test

From each CE, ping the other loopbacks with `source Loopback0`. Every pair answers, except `CE1` and `CE4`.

Save with `write memory` on the ten routers.

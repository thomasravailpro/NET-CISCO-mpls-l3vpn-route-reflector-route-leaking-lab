# Architecture

![Lab topology](images/topology.svg)

## 1. Role of each router

| Router | Role | Knows the customer routes |
|---|---|---|
| `CE1` to `CE4` | Customer sites, eBGP with their PE | Yes |
| `PE1` to `PE3` | Hold the VRFs, add and remove the VPN label | Yes, for the VRFs they import |
| `P1`, `P2` | Switch the packets on their label | No |
| `RR1` | Sends the VPNv4 routes of each PE to the others | Yes, but it does not forward the traffic |

## 2. Core

- **OSPF** announces the loopbacks and the core links.
- **LDP** gives a label to each of these prefixes. `mpls ldp autoconfig` enables it on every OSPF interface.
- **`mpls ldp sync`** announces a link with the maximum cost until LDP is ready on it. The traffic avoids this link if another path exists.

## 3. VPN routes

Each PE has one VPNv4 session, with `RR1`. The route distinguisher makes the customer prefixes unique, and the route target decides which VRFs import them.

`RR1` is connected to `P1` and `P2`, so it could become a transit path if the link between them fails. `max-metric router-lsa` prevents that while another path exists. Its loopback stays reachable, so the BGP sessions stay up.

A packet between two sites carries two labels:

| Label | Given by | Used for |
|---|---|---|
| Outer | LDP | Reaching the remote PE |
| Inner | BGP VPNv4 | Finding the VRF and the CE on the remote PE |

The last P router removes the outer label before the remote PE.

## 4. Two sites in the same AS

`CE3` and `CE4` both use AS 30. A router rejects a route that already contains its own AS, so each one would refuse the routes of the other. With `as-override`, `PE3` replaces AS 30 with AS 100 before it sends the route.

## 5. Route leaking

A VRF imports the route target of another VRF, in addition to its own:

| VRF | Exports | Imports |
|---|---|---|
| `HOMOL` | `999:999` | `999:999` and `123:123` |
| `PROD` | `123:123` | `123:123`, `999:999` and `456:456` |
| `TEST` | `456:456` | `456:456` and `123:123` |

- **The import must exist on both sides.** Otherwise one site has a route and the other has no return route.
- **Every PE that holds `PROD` needs the same imports.** Here, that is `PE2` and `PE3`.
- **The leaking is not transitive.** An imported route is not exported again, so `PROD` does not connect `HOMOL` to `TEST`.

## 6. Limits

Leaking connects the VRFs, but it does not filter the traffic between them. To control the flows, use a firewall between the VRFs instead.

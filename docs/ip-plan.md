# IP plan

## Routers

| Router | AS | `Loopback0` |
|---|---|---|
| `PE1` | 100 | `100.1.1.1/32` |
| `P1` | 100 | `100.2.2.2/32` |
| `P2` | 100 | `100.3.3.3/32` |
| `PE2` | 100 | `100.4.4.4/32` |
| `PE3` | 100 | `100.5.5.5/32` |
| `RR1` | 100 | `100.6.6.6/32` |
| `CE1` | 10 | `200.1.1.1/32` |
| `CE2` | 20 | `200.2.2.2/32` |
| `CE3` | 30 | `200.3.3.3/32` |
| `CE4` | 30 | `200.4.4.4/32` |

`P1` and `P2` do not run BGP. The CE loopbacks represent the customer networks.

## Core links

| Subnet | Side A | Side B |
|---|---|---|
| `1.1.1.0/24` | `PE1` Gi0/1 `.1` | `P1` Gi0/1 `.2` |
| `2.2.2.0/24` | `P1` Gi0/0 `.1` | `P2` Gi0/0 `.2` |
| `3.3.3.0/24` | `PE3` Gi0/1 `.1` | `P2` Gi0/1 `.2` |
| `4.4.4.0/24` | `PE2` Gi0/2 `.1` | `P1` Gi0/2 `.2` |
| `5.5.5.0/24` | `PE2` Gi0/3 `.1` | `P2` Gi0/3 `.2` |
| `6.6.6.0/24` | `RR1` Gi0/0 `.1` | `P1` Gi0/3 `.2` |
| `7.7.7.0/24` | `RR1` Gi0/1 `.1` | `P2` Gi0/2 `.2` |

These are public addresses, used here only because the lab is isolated.

## Customer links

| Subnet | PE side | CE side | VRF |
|---|---|---|---|
| `10.0.10.0/24` | `PE1` Gi0/0 `.1` | `CE1` Gi0/0 `.2` | `HOMOL` |
| `10.0.20.0/24` | `PE2` Gi0/0 `.1` | `CE2` Gi0/0 `.2` | `PROD` |
| `10.0.30.0/24` | `PE3` Gi0/0 `.1` | `CE3` Gi0/0 `.2` | `PROD` |
| `10.0.40.0/24` | `PE3` Gi0/2 `.1` | `CE4` Gi0/0 `.2` | `TEST` |

## Route distinguishers and route targets

| VRF | PE | RD | Exported RT | Imported RT |
|---|---|---|---|---|
| `HOMOL` | `PE1` | `999:999` | `999:999` | `999:999`, `123:123` |
| `PROD` | `PE2`, `PE3` | `123:123` | `123:123` | `123:123`, `999:999`, `456:456` |
| `TEST` | `PE3` | `456:456` | `456:456` | `456:456`, `123:123` |

# Cisco MPLS L3VPN Lab with Route Reflector and Route Leaking

A provider network that carries **three customer VRFs over one MPLS core**, on Cisco IOSv in Cisco Modeling Labs (CML).

The PE routers exchange the VPNv4 routes through a route reflector. The `PROD` VRF also exchanges routes with `HOMOL` and `TEST`, which stay isolated from each other.

![Lab topology](docs/images/topology.svg)

## Features

- OSPF and LDP in the core, with LDP-IGP synchronization
- VPNv4 iBGP through one route reflector, kept out of the data path
- Three VRFs on three PE routers, with eBGP to each CE
- `as-override` for two sites that share the same AS
- Route leaking between VRFs, with route targets

## Documentation

| Page | Content |
|---|---|
| [Architecture](docs/architecture.md) | Role of each router, labels, how the leaking works |
| [IP plan](docs/ip-plan.md) | Addresses, AS numbers, RDs and RTs |
| [Build guide](docs/build-guide.md) | Step-by-step build, with checks |
| [Validation](docs/validation.md) | Outputs from the running lab |
| [Configurations](configs/) | The ten routers |

Built on CML 2.10 with IOSv 15.9(3)M10. The [CML topology](topology/mpls-l3vpn-lab.yaml) is included, the Cisco image is not. This is a learning lab: single route reflector, no OSPF, LDP or BGP authentication, and no filtering of the traffic between the leaked VRFs.

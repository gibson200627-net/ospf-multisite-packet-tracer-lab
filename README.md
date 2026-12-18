# Dynamic Routing with OSPF (Cisco Packet Tracer)

A multi-site network lab built in Cisco Packet Tracer 7.3, using **OSPF (process 1, area 0)** for internal dynamic routing and static/floating default routes toward two ISPs (Airtel and Jio).

## Files

| Path | Description |
|---|---|
| `Dynamic_Routing_OSPF.pkt` | The Packet Tracer project (open with Packet Tracer 7.3 or later) |
| `configs/` | Running configs exported from each router and switch |
| `topology/` | Place a topology screenshot here (`topology.png`) |

## Devices

- **Routers:** Server's_router, Accounts_Dep_Router (A-D-Router), General_router (G_router), Developing_team_router (D-T-Router), Chennai edge router
- **ISPs:** Airtel, Jio
- **Switching:** 1x 3560 multilayer switch, 2960 access switches (Staffs, Switch0/2/4/5)
- **Chennai branch:** wireless router, access point, branch server
- **End devices:** PCs, laptops, smartphones, printer

## OSPF Design

All OSPF routers are in **process 1, area 0**.

| Router | Networks advertised |
|---|---|
| A-D-Router | 10.0.3.0/30, 10.0.4.0/24, 10.0.5.0/30, 10.0.10.0/30 |
| G_router | 10.0.7.0/30, 10.0.8.0/24, 10.0.9.0/24, 10.0.10.0/30 |
| D-T-Router | 10.0.5.0/30, 10.0.6.0/24, 10.0.7.0/30 |
| Multilayer switch | 10.0.2.0/30 |
| Chennai edge | 192.168.1.0/24, 192.168.3.0/24 |

## Internet Edge (Chennai)

- Primary default route via Airtel: `0.0.0.0/0 -> 192.168.100.1`
- Backup (floating, AD 10) via Jio: `0.0.0.0/0 -> 192.168.200.1`
- Airtel and Jio each have a static return route to `192.168.3.0/24`

## Known Issues / To Do

- [ ] Server's_router has no `router ospf` section configured
- [ ] Subnet/mask mismatches on the 10.0.10.x link (Server's_router Fa0/0, A-D-Router Se3/0, G_router Se2/0)
- [ ] Mask mismatch on the 10.0.2.x link (Server's_router Fa1/0 is /30, multilayer switch Fa0/1 is /24)
- [ ] Add `default-information originate` on the Chennai router so OSPF routers learn the default route
- [ ] Some end devices have no static IP/DHCP assigned

## How to Use

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (7.3+).
2. Open `Dynamic_Routing_OSPF.pkt`.
3. Verify routing with `show ip route`, `show ip ospf neighbor`, and `ping` between sites.

# Departmental VLAN Network (Cisco Packet Tracer)

## Aim
I started with a single network where all devices were together.
Then I split it into separate IT and HR departments, which I think could help organise an office and limit the broadcast traffic.

## Network design
Equipment: 2911 router, 2960 switch, 4 PCs, 1 server.

| VLAN | Department | Subnet | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/26 | 192.168.10.1 |
| 20 | HR | 192.168.10.64/26 | 192.168.10.65 |

| Device | Switch port | VLAN |
|---|---|---|
| PC0 | Fa0/2 | 10 |
| PC1 | Fa0/3 | 10 |
| PC2 | Fa0/4 | 20 |
| PC3 | Fa0/5 | 20 |
| Server (192.168.10.10) | Fa0/6 | 10 |

## What I configured
- Switch: two VLANs, access ports and a trunk (Gig0/1).
- Router: a subinterface for each VLAN (router-on-a-stick)
  and a DHCP helper address for HR.
- Server: DHCP pools for both departments, DNS and HTTP.

## Testing
- All four PCs received the correct addresses by DHCP.
- An HR PC could ping the server.
- The same PC loaded http://intranet.office.local.

## What I learned
I learned how a switch uses MAC addresses to work out which
device is on each port. At first I found that the MAC address table only
showed the router, so I had to generate traffic with pings and then
matched each device to its port.

I learned that splitting devices into VLANs separates them,
so a router is needed for the departments to communicate. A DHCP
helper address is needed because HR's requests wouldn't
reach the server in the IT network without it.

## Possible improvement
Add ACLs to control what HR can access in the IT network.

## Screenshots
![Topology](topology.png)
![Switch VLANs](switch-vlans.png)
![Switch trunk](switch-trunk.png)
![Router interfaces](router-interfaces.png)
![Server DHCP pools](server-dhcp.png)
![Ping from PC2](pc2-ping.png)
![Intranet page on PC2](pc2-intranet.png)

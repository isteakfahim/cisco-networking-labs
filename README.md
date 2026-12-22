# Cisco Networking Labs

Lab work from the Computer Networks course at American International University-Bangladesh (AIUB), built in Cisco Packet Tracer. Each folder holds the Packet Tracer file for one lab. Labs 01 to 03 also include the device configurations as text.

| Lab | Topics |
| --- | --- |
| [01 Inter-VLAN routing](01-inter-vlan-routing) | VLANs, 802.1Q trunking, VTP, router-on-a-stick |
| [02 OSPF](02-ospf) | Single-area OSPF, wildcard masks, /30 serial links |
| [03 EIGRP](03-eigrp) | EIGRP across three routers |
| [04 Basic VLAN](04-Basic_Vlan) | VLANs, access and trunk ports, management VLAN |
| [05 VLSM](05-Vlsm) | VLSM subnetting, RIPv2 |

## 01 Inter-VLAN routing

One router and three switches. VLANs separate user groups, and the router connects them through 802.1Q subinterfaces on `Fa0/1`.

| VLAN | Name | Gateway | Access ports on S2 |
| --- | --- | --- | --- |
| 10 | faculty-staff | 172.17.10.1/24 | Fa0/11-17 |
| 20 | students | 172.17.20.1/24 | Fa0/18-24 |
| 30 | guest | 172.17.30.1/24 | Fa0/6-10 |
| 99 | management (native) | 172.17.99.1/24 | - |

The server network is 172.17.50.0/24, on router interface `Fa0/0`. S1 is the VTP server; S2 and S3 are clients.

## 02 OSPF

Three routers linked in a triangle, all in OSPF area 0 (process 1).

| Network | Used for |
| --- | --- |
| 172.16.1.16/28 | R1 LAN |
| 10.10.10.0/24 | R2 LAN |
| 172.16.1.32/29 | R3 LAN |
| 192.168.10.0/30 | R1 to R2 |
| 192.168.10.4/30 | R1 to R3 |
| 192.168.10.8/30 | R2 to R3 |

Check it with `show ip ospf neighbor` and `show ip route ospf`.

## 03 EIGRP

Three routers in a line (Router0, Router3, Router2), using EIGRP autonomous system 10.

| Network | Used for |
| --- | --- |
| 200.20.20.0/29 | Router0 LAN |
| 172.16.0.0/16 | Router3 LAN |
| 213.10.10.0/24 | Router2 LAN |
| 10.0.0.0/8 | Router0 to Router3 |
| 195.10.10.0/30 | Router3 to Router2 |

Check it with `show ip eigrp neighbors` and `show ip route eigrp`.

## 04 Basic VLAN

Three switches and six PCs. Trunk ports `Fa0/1-5` carry the VLANs between switches, with VLAN 99 as the native VLAN. There is no router, so only PCs in the same VLAN can reach each other.

| VLAN | Name | Network | Access ports | PCs |
| --- | --- | --- | --- | --- |
| 10 | faculty/staff | 172.17.10.0/24 | Fa0/11-17 | PC0, PC3 |
| 20 | students | 172.17.20.0/24 | Fa0/18-24 | PC1, PC4 |
| 30 | guest | 172.17.30.0/24 | Fa0/6-10 | PC2, PC5 |
| 99 | management (native) | 172.17.99.0/24 | - | - |

Check it with `show vlan brief` and `show interfaces trunk`.

## 05 VLSM

The network 192.168.1.0/24 is divided into nine subnets, sized for each LAN and WAN link. The three routers exchange routes with RIPv2.

| Subnet | Used for | Hosts needed |
| --- | --- | --- |
| 192.168.1.0/26 | Router2 (HQ) LAN 1 | 50 |
| 192.168.1.64/26 | Router2 (HQ) LAN 2 | 50 |
| 192.168.1.128/27 | Router0 (Branch 1) LAN 1 | 20 |
| 192.168.1.160/27 | Router0 (Branch 1) LAN 2 | 20 |
| 192.168.1.192/28 | Router1 (Branch 2) LAN 1 | 12 |
| 192.168.1.208/28 | Router1 (Branch 2) LAN 2 | 12 |
| 192.168.1.224/30 | Router2 to Router0 | 2 |
| 192.168.1.228/30 | Router0 to Router1 | 2 |
| 192.168.1.236/30 | Router2 to Router1 | 2 |

Check it with `show ip route rip`.

## Note

The passwords in these configurations are simple lab values, not for use on real devices.

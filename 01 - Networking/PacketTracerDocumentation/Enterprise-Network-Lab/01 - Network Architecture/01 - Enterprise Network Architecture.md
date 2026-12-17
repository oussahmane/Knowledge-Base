# Enterprise Network Infrastructure
## Cisco Packet Tracer — Network Design and Implementation

**Project:** Enterprise Company Network  
**Platform:** Cisco Packet Tracer  
**Status:** Initial infrastructure implemented and connectivity verified  
**Architecture:** Router-on-a-stick with two Layer 2 access switches

---

## 1. Project Overview

This project simulates the network infrastructure of a small-to-medium-sized company.

The network provides connectivity for multiple departments, centralized server services, guest wireless access, shared printers, and network management.

The infrastructure uses VLAN segmentation to separate departments and services logically while allowing controlled communication through inter-VLAN routing.

### Project objectives

- Design a segmented enterprise network.
- Configure VLANs for company departments and infrastructure.
- Implement inter-VLAN routing using router-on-a-stick.
- Connect multiple switches using IEEE 802.1Q trunking.
- Configure centralized DHCP and DNS services.
- Provide guest wireless connectivity.
- Connect shared network printers.
- Implement and verify Spanning Tree Protocol.
- Establish a foundation for enterprise network security and expansion.

## 2. Network Architecture

### 2.1 Network devices

| Device | Hostname | Quantity | Function |
|---|---|---:|---|
| Cisco IR8340 | R1 | 1 | Routing and inter-VLAN communication |
| Cisco Catalyst 2960 | SW1 | 1 | Main access switch |
| Cisco Catalyst 2960 | SW2 | 1 | Additional access switch |
| Server-PT | Server0 | 1 | DHCP and DNS services |
| AccessPoint-PT | Company-Guest | 1 | Guest wireless access |
| PC-PT | Employee PCs | 12 | Department workstations |
| Printer-PT | Printers | 2 | Shared network printing |
| Laptop-PT / Smartphone-PT | Guest clients | Multiple | Wireless clients |

### 2.2 Physical topology

The network follows a hierarchical arrangement:

```text
                    R1 — IR8340
                         |
                    802.1Q Trunk
                         |
                    SW1 — 2960
                    /         \
             Employee PCs    SW2 — 2960
                  |           /    |    \
              Server0      PCs  Printers
                  |
              Guest AP
                  |
          Wireless Guest Clients
```

SW1 provides the connection to the router and Server0. SW2 expands the number of available access ports.

### 2.3 Main physical connections

| Source | Interface | Destination | Interface |
|---|---|---|---|
| R1 | Gi0/0/0 | SW1 | Gi0/1 |
| SW1 | Gi0/2 | SW2 | Gi0/2 |
| SW1 | Fa0/7 | Server0 | Fa0 |
| SW1 | Fa0/8 | AccessPoint-PT | Ethernet |
| SW2 | Fa0/7 | Printer1 | Ethernet |
| SW2 | Fa0/8 | Printer2 | Ethernet |

The switch-to-switch connection uses an 802.1Q trunk.

## 3. VLAN Architecture

Seven VLANs were created to separate company departments and infrastructure.

| VLAN ID | VLAN Name | Purpose | Network |
|---:|---|---|---|
| 10 | IT | IT department | 192.168.10.0/24 |
| 20 | RH | Human Resources | 192.168.20.0/24 |
| 30 | FINANCE | Finance department | 192.168.30.0/24 |
| 40 | SERVERS | Centralized services | 192.168.40.0/24 |
| 50 | PRINTERS | Shared printers | 192.168.50.0/24 |
| 60 | GUEST | Guest wireless network | 192.168.60.0/24 |
| 99 | MANAGEMENT | Network administration | 192.168.99.0/24 |

### 3.1 VLAN gateways

The IR8340 provides the default gateway for each VLAN.

| VLAN | Gateway |
|---:|---|
| 10 | 192.168.10.1 |
| 20 | 192.168.20.1 |
| 30 | 192.168.30.1 |
| 40 | 192.168.40.1 |
| 50 | 192.168.50.1 |
| 60 | 192.168.60.1 |
| 99 | 192.168.99.1 |

Subnet mask for all VLANs: `255.255.255.0`.

## 4. IP Addressing Plan

### 4.1 Infrastructure addressing

| Device | IP Address | VLAN |
|---|---|---:|
| R1 VLAN 10 gateway | 192.168.10.1 | 10 |
| R1 VLAN 20 gateway | 192.168.20.1 | 20 |
| R1 VLAN 30 gateway | 192.168.30.1 | 30 |
| R1 VLAN 40 gateway | 192.168.40.1 | 40 |
| R1 VLAN 50 gateway | 192.168.50.1 | 50 |
| R1 VLAN 60 gateway | 192.168.60.1 | 60 |
| R1 VLAN 99 gateway | 192.168.99.1 | 99 |
| Server0 | 192.168.40.10 | 40 |
| Printer1 | 192.168.50.10 | 50 |
| Printer2 | 192.168.50.11 | 50 |

### 4.2 DHCP addressing

Server0 provides DHCP services for employee and guest networks.

| Pool | VLAN | Starting IP | Maximum Users | Gateway |
|---|---:|---|---:|---|
| IT_POOL | 10 | 192.168.10.100 | 100 | 192.168.10.1 |
| RH_POOL | 20 | 192.168.20.100 | 100 | 192.168.20.1 |
| FINANCE_POOL | 30 | 192.168.30.100 | 100 | 192.168.30.1 |
| GUEST_POOL | 60 | 192.168.60.100 | 100 | 192.168.60.1 |

DNS server distributed by DHCP: `192.168.40.10`.

Servers and printers use static addressing.

## 5. Router Configuration — R1

### 5.1 Router-on-a-stick

Physical interface connected to SW1:

`GigabitEthernet0/0/0`

The physical interface carries tagged traffic for all seven VLANs.

```cisco
enable
configure terminal

hostname R1

interface GigabitEthernet0/0/0
 no ip address
 no shutdown
exit
```

### 5.2 VLAN subinterfaces

```cisco
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
exit

interface GigabitEthernet0/0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
exit
```

### 5.3 DHCP relay configuration

Because DHCP broadcasts do not cross Layer 3 boundaries automatically, the router forwards DHCP requests to Server0.

```cisco
interface GigabitEthernet0/0/0.10
 ip helper-address 192.168.40.10
exit

interface GigabitEthernet0/0/0.20
 ip helper-address 192.168.40.10
exit

interface GigabitEthernet0/0/0.30
 ip helper-address 192.168.40.10
exit

interface GigabitEthernet0/0/0.60
 ip helper-address 192.168.40.10
exit

end
write memory
```

No DHCP relay is required on VLAN 40 because Server0 is directly connected to that network. VLANs 50 and 99 currently use static addressing.

### 5.4 Router verification

```cisco
show ip interface brief
show ip route
show ip arp
show running-config
```

Expected routing table entries:

```text
192.168.10.0/24
192.168.20.0/24
192.168.30.0/24
192.168.40.0/24
192.168.50.0/24
192.168.60.0/24
192.168.99.0/24
```

All seven networks should appear as directly connected routes.

## 6. Switch Configuration — SW1

### 6.1 VLAN creation

```cisco
enable
configure terminal

hostname SW1

vlan 10
 name IT
exit

vlan 20
 name RH
exit

vlan 30
 name FINANCE
exit

vlan 40
 name SERVERS
exit

vlan 50
 name PRINTERS
exit

vlan 60
 name GUEST
exit

vlan 99
 name MANAGEMENT
exit
```

### 6.2 Access port assignments

| Interface | Device | VLAN |
|---|---|---:|
| Fa0/1–2 | IT PCs | 10 |
| Fa0/3–4 | HR PCs | 20 |
| Fa0/5–6 | Finance PCs | 30 |
| Fa0/7 | Server0 | 40 |
| Fa0/8 | Guest AP | 60 |

### 6.3 Access port configuration

```cisco
interface range FastEthernet0/1-2
 switchport mode access
 switchport access vlan 10
exit

interface range FastEthernet0/3-4
 switchport mode access
 switchport access vlan 20
exit

interface range FastEthernet0/5-6
 switchport mode access
 switchport access vlan 30
exit

interface FastEthernet0/7
 description COMPANY-SERVER
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
exit

interface FastEthernet0/8
 description GUEST-WIRELESS-AP
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
exit
```

### 6.4 Router trunk

```cisco
interface GigabitEthernet0/1
 description TRUNK-TO-R1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99
 no shutdown
exit
```

### 6.5 Switch-to-switch trunk

```cisco
interface GigabitEthernet0/2
 description TRUNK-TO-SW2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99
 no shutdown
exit

end
write memory
```

## 7. Switch Configuration — SW2

### 7.1 VLAN creation

SW2 has the same seven VLANs:

```cisco
enable
configure terminal

hostname SW2

vlan 10
 name IT
exit

vlan 20
 name RH
exit

vlan 30
 name FINANCE
exit

vlan 40
 name SERVERS
exit

vlan 50
 name PRINTERS
exit

vlan 60
 name GUEST
exit

vlan 99
 name MANAGEMENT
exit
```

### 7.2 Access port assignments

| Interface | Device | VLAN |
|---|---|---:|
| Fa0/1–2 | IT PCs | 10 |
| Fa0/3–4 | HR PCs | 20 |
| Fa0/5–6 | Finance PCs | 30 |
| Fa0/7–8 | Network printers | 50 |

### 7.3 Access port configuration

```cisco
interface range FastEthernet0/1-2
 description IT-WORKSTATIONS
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit

interface range FastEthernet0/3-4
 description HR-WORKSTATIONS
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit

interface range FastEthernet0/5-6
 description FINANCE-WORKSTATIONS
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
exit

interface range FastEthernet0/7-8
 description NETWORK-PRINTERS
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
exit
```

### 7.4 Switch-to-switch trunk

The actual verified trunk interface on SW2 is GigabitEthernet0/2.

```cisco
interface GigabitEthernet0/2
 description TRUNK-TO-SW1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99
 no shutdown
exit

end
write memory
```

## 8. Centralized Server Services

Server0 is connected to SW1 Fa0/7 in VLAN 40.

### 8.1 Server0 static configuration

| Parameter | Value |
|---|---|
| IP Address | 192.168.40.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.40.1 |
| DNS Server | 192.168.40.10 |

### 8.2 DHCP service

DHCP is enabled on Server0.

Four DHCP pools have been created:

- IT_POOL
- RH_POOL
- FINANCE_POOL
- GUEST_POOL

Each pool provides a default gateway, DNS server, subnet mask, and address range.

### 8.3 DNS service

DNS is enabled on Server0.

The planned internal DNS record is:

| Hostname | Address |
|---|---|
| intranet.company.local | 192.168.40.10 |

Additional internal records can be introduced when more services are deployed.

## 9. Wireless Guest Infrastructure

A standalone AccessPoint-PT is connected to SW1 Fa0/8.

Its wired connection belongs to VLAN 60.

### Wireless design

| Parameter | Value |
|---|---|
| SSID | Company-Guest |
| VLAN | 60 |
| Network | 192.168.60.0/24 |
| Gateway | 192.168.60.1 |
| DHCP server | 192.168.40.10 |
| Authentication | Depends on AP model capabilities |

Guest clients use the DHCP pool configured on Server0.

**Security note:** Guest isolation has not yet been implemented. The current router permits inter-VLAN routing, so guests may be able to reach internal company networks. Extended ACLs will be added in a later phase.

## 10. Spanning Tree Protocol

Both switches use PVST.

The verified STP results show:

- SW2 is currently the root bridge for all seven VLANs.
- SW1 uses its GigabitEthernet0/2 as its root port toward SW2.
- Trunk links are forwarding.
- No redundant Layer 2 links have been configured yet.

The future design will deliberately configure SW1 as the primary root bridge and SW2 as the secondary root bridge.

## 11. Verification and Testing

### 11.1 Switch verification

```cisco
show vlan brief
show interfaces trunk
show interfaces status
show spanning-tree
show mac address-table
```

### 11.2 Router verification

```cisco
show ip interface brief
show ip route
show ip arp
show running-config
```

### 11.3 Connectivity verification

Tests performed during implementation included:

- Router-to-PC connectivity.
- PC-to-PC connectivity within the same VLAN.
- Inter-VLAN communication.
- Server-to-department communication.
- DHCP address allocation.
- Communication across SW1 and SW2.
- Printer reachability.
- VLAN trunk forwarding.

The network was reported operational after the expansion and testing phases.

## 12. Current Network Status

| Component | Status |
|---|---|
| Router-on-a-stick | Operational |
| VLANs 10, 20, 30 | Operational |
| VLANs 40, 50, 60, 99 | Created and routed |
| SW1 | Operational |
| SW2 | Operational |
| 802.1Q trunks | Operational |
| DHCP | Operational |
| DNS | Operational |
| Guest wireless infrastructure | Deployed |
| Network printers | Connected |
| Inter-VLAN routing | Operational |
| STP | Operational |
| Guest isolation | Not yet implemented |
| SSH administration | Not yet implemented |
| Switch management IPs | Not yet implemented |
| Internet connectivity | Not yet implemented |
| NAT/PAT | Not yet implemented |

## 13. Future Implementation Roadmap

### Phase 1 — Network Management
- Configure management IP addresses for SW1 and SW2 in VLAN 99.
- Configure SSH version 2.
- Create administrative accounts.
- Restrict remote management access.

### Phase 2 — Enterprise Security
- Configure extended ACLs.
- Isolate guest wireless clients.
- Restrict Finance network access.
- Implement switch port security.
- Enable BPDU Guard and DHCP snooping where supported.

### Phase 3 — Company Services
- Configure the HTTP intranet.
- Add internal DNS records.
- Expand server services.
- Document service addressing and dependencies.

### Phase 4 — Internet Connectivity
- Add ISP router.
- Configure WAN addressing.
- Configure default routing.
- Implement NAT/PAT.
- Test outbound Internet connectivity.

### Phase 5 — Enterprise Expansion
- Add employee wireless VLAN.
- Add VoIP VLAN.
- Add CCTV and IoT VLANs if required.
- Expand access switches and departments.

### Phase 6 — Availability and Monitoring
- Configure primary and secondary STP root bridges.
- Implement EtherChannel.
- Add redundant uplinks where supported.
- Configure NTP, Syslog and SNMP.
- Establish configuration backups.

---

## 14. Design Principles

The following principles guide this project:

1. Each department and infrastructure service has a dedicated VLAN.
2. Router-on-a-stick provides inter-VLAN routing.
3. Trunk links carry only the VLANs required by the design.
4. DHCP and DNS are centralized on Server0 for the current scale.
5. Infrastructure devices will be managed through VLAN 99.
6. Guest access will be isolated from internal company resources.
7. Every network change must be verified before moving to the next phase.
8. Network documentation must be updated as the infrastructure evolves.

**End of current implementation documentation.**

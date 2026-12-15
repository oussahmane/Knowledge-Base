# Inter-VLAN Routing Lab

## 1. Lab Overview

### Objective

Configure inter-VLAN routing using a router connected to a Cisco Catalyst WS-C2960+48PST-L switch.

The Catalyst 2960+ is a Layer 2 switch. It separates devices into VLANs but does not provide the normal Layer 3 inter-VLAN routing functionality.

An external router will provide routing between VLANs using one physical interface and multiple logical subinterfaces.

This technique is called **Router-on-a-Stick**.

### Requirements

|Component|Description|
|---|---|
|Switch|Cisco Catalyst WS-C2960+48PST-L|
|Switch IOS|15.2(4)E8|
|Router|Cisco router supporting 802.1Q subinterfaces|
|Switch-router connection|GigabitEthernet trunk|
|Configuration method|Console|
|Routing method|Router-on-a-Stick|

The router model is not specified. Confirm that its interface supports 802.1Q encapsulation and subinterfaces before applying the configuration.

## 2. Network Topology

```
                    ROUTER
                 G0/0 (Trunk)
                       |
                       |
                    Gi0/1
               +---------------+
               |  CATALYST 2960+|
               +---------------+
                 |     |     |
                 |     |     |
              VLAN20 VLAN30 VLAN40
                 |     |     |
              PC-ADM PC-IT SERVER
```

The router uses one physical interface with several subinterfaces.

Each subinterface acts as the default gateway for a VLAN.

## 3. VLAN and IP Addressing Plan

Use the VLAN design from the previous lab.

|VLAN|Name|Network|Default gateway|
|---|---|---|---|
|10|MANAGEMENT|192.168.10.0/24|192.168.10.1|
|20|ADMIN|192.168.20.0/24|192.168.20.1|
|30|IT|192.168.30.0/24|192.168.30.1|
|40|SERVERS|192.168.40.0/24|192.168.40.1|
|50|GUEST|192.168.50.0/24|192.168.50.1|
|60|PRINTERS|192.168.60.0/24|192.168.60.1|
|99|NET-MGMT|192.168.99.0/24|192.168.99.1|
|999|NATIVE|No IP subnet|None|

Example device addresses:

|Device|VLAN|IP address|
|---|---|---|
|PC-ADMIN|20|192.168.20.10|
|PC-IT|30|192.168.30.10|
|SERVER-01|40|192.168.40.10|
|PC-GUEST|50|192.168.50.10|
|PRINTER-01|60|192.168.60.10|
|Switch management|99|192.168.99.2|

Subnet mask for these examples: `255.255.255.0`.

These are lab addresses, not automatically assigned addresses.

## 4. Step 1 - Verify VLAN Configuration on the Switch

Connect to the switch:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

Enter privileged mode:

```
Switch> enable
```

Verify the VLANs:

```
Switch# show vlan brief
```

Confirm that the following VLANs exist:

```
10
20
30
40
50
60
99
999
```

Verify the intended access-port assignments:

```
Switch# show interfaces status
```

If a VLAN is missing, create it:

```
Switch# configure terminal

Switch(config)# vlan 10
Switch(config-vlan)# name MANAGEMENT
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name ADMIN
Switch(config-vlan)# exit

Switch(config)# vlan 30
Switch(config-vlan)# name IT
Switch(config-vlan)# exit

Switch(config)# vlan 40
Switch(config-vlan)# name SERVERS
Switch(config-vlan)# exit

Switch(config)# vlan 50
Switch(config-vlan)# name GUEST
Switch(config-vlan)# exit

Switch(config)# vlan 60
Switch(config-vlan)# name PRINTERS
Switch(config-vlan)# exit

Switch(config)# vlan 99
Switch(config-vlan)# name NET-MGMT
Switch(config-vlan)# exit

Switch(config)# vlan 999
Switch(config-vlan)# name NATIVE
Switch(config-vlan)# end
```

## 5. Step 2 - Configure the Switch Trunk Port

Assume the router is connected to the switch through:

```
Switch Gi0/1 <----> Router G0/0
```

First, verify the physical connection.

Configure the switch interface:

```
Switch# configure terminal

Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# description TRUNK_TO_ROUTER
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 999
Switch(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
Switch(config-if)# no shutdown

Switch(config-if)# end
```

Verify the trunk:

```
Switch# show interfaces trunk
```

Inspect the interface configuration:

```
Switch# show interfaces gigabitEthernet 0/1 switchport
```

Expected properties:

- Administrative mode: trunk.
    
- Operational mode: trunk when the link is active.
    
- Native VLAN: 999.
    
- Allowed VLANs: 10,20,30,40,50,60,99,999.
    

## 6. Step 3 - Configure Router Subinterfaces

Connect to the router console.

Assume the router interface connected to the switch is `GigabitEthernet0/0`.

Enter configuration mode:

```
Router> enable
Router# configure terminal
```

Enable the physical interface:

```
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
```

Do not assign a normal gateway IP address to the physical interface. The gateway addresses will be assigned to its subinterfaces.

### VLAN 10 - MANAGEMENT

```
Router(config)# interface gigabitEthernet 0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 20 - ADMIN

```
Router(config)# interface gigabitEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 30 - IT

```
Router(config)# interface gigabitEthernet 0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 40 - SERVERS

```
Router(config)# interface gigabitEthernet 0/0.40
Router(config-subif)# encapsulation dot1Q 40
Router(config-subif)# ip address 192.168.40.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 50 - GUEST

```
Router(config)# interface gigabitEthernet 0/0.50
Router(config-subif)# encapsulation dot1Q 50
Router(config-subif)# ip address 192.168.50.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 60 - PRINTERS

```
Router(config)# interface gigabitEthernet 0/0.60
Router(config-subif)# encapsulation dot1Q 60
Router(config-subif)# ip address 192.168.60.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 99 - NET-MGMT

```
Router(config)# interface gigabitEthernet 0/0.99
Router(config-subif)# encapsulation dot1Q 99
Router(config-subif)# ip address 192.168.99.1 255.255.255.0
Router(config-subif)# exit
```

### VLAN 999 - Native VLAN

Configure the native VLAN consistently with the switch:

```
Router(config)# interface gigabitEthernet 0/0.999
Router(config-subif)# encapsulation dot1Q 999 native
Router(config-subif)# exit
```

No IP address is needed on this native VLAN subinterface for this lab.

Finish:

```
Router(config)# end
```

**Important:** The native VLAN must match on both ends. The switch and router must agree that VLAN 999 carries untagged traffic.

## 7. Step 4 - Verify Router Configuration

Display the interfaces:

```
Router# show ip interface brief
```

Display the routing table:

```
Router# show ip route
```

Expected connected networks include:

```
192.168.10.0/24
192.168.20.0/24
192.168.30.0/24
192.168.40.0/24
192.168.50.0/24
192.168.60.0/24
192.168.99.0/24
```

These networks should appear as directly connected when the corresponding subinterfaces are operational.

Check the interface configuration:

```
Router# show running-config
```

## 8. Step 5 - Configure End Devices

Configure each device with a static IP address or use a DHCP server.

### PC-ADMIN

```
IP address:      192.168.20.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.20.1
```

### PC-IT

```
IP address:      192.168.30.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.30.1
```

### SERVER-01

```
IP address:      192.168.40.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.40.1
```

### PC-GUEST

```
IP address:      192.168.50.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.50.1
```

### PRINTER-01

```
IP address:      192.168.60.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.60.1
```

Ensure that each device is connected to an access port assigned to its VLAN.

## 9. Step 6 - Test Inter-VLAN Routing

### Test 1: Ping the Local Gateway

From PC-ADMIN:

```
ping 192.168.20.1
```

From PC-IT:

```
ping 192.168.30.1
```

Both should reach their respective router subinterfaces.

### Test 2: Ping Another VLAN

From PC-ADMIN:

```
ping 192.168.30.10
```

This tests communication from VLAN 20 to VLAN 30.

### Test 3: Test Server Connectivity

From PC-ADMIN:

```
ping 192.168.40.10
```

This tests communication with VLAN 40.

### Test 4: Test Guest Connectivity

From PC-GUEST:

```
ping 192.168.20.10
```

This may succeed in the initial unrestricted lab configuration.

In a real network, guest access should normally be restricted using router ACLs or firewall rules.

**Note:** A failed ping does not automatically mean routing is broken. Check device firewalls, ICMP policies and host configuration too.

## 10. Step 7 - Understand the Routing Process

When PC-ADMIN communicates with PC-IT:

1. PC-ADMIN determines that the destination is outside its local subnet.
    
2. PC-ADMIN sends the packet to its default gateway, `192.168.20.1`.
    
3. The switch forwards the Ethernet frame through the trunk.
    
4. The trunk carries VLAN 20 traffic to the router.
    
5. The router receives the packet on subinterface G0/0.20.
    
6. The router checks its routing table.
    
7. The router forwards the packet through subinterface G0/0.30.
    
8. The switch receives the VLAN 30 frame.
    
9. The switch forwards it to the destination PC-IT port.
    

The router performs Layer 3 routing, while the switch performs Layer 2 forwarding.

## 11. Step 8 - Verify the Complete Network

### On the Switch

```
Switch# show vlan brief
Switch# show interfaces trunk
Switch# show interfaces status
Switch# show mac address-table
Switch# show spanning-tree
```

### On the Router

```
Router# show ip interface brief
Router# show ip route
Router# show running-config
```

### On End Devices

Linux:

```
ip addr
ip route
ping 192.168.20.1
traceroute 192.168.30.10
```

Windows:

```
ipconfig
route print
ping 192.168.20.1
tracert 192.168.30.10
```

## 12. Troubleshooting

### Problem 1 - Router Subinterface Is Down

Check:

```
Router# show ip interface brief
```

Verify that:

- The physical router interface is enabled.
    
- The switch trunk is operational.
    
- The cable and interfaces are working.
    
- The correct router interface was configured.
    

A subinterface depends on its physical parent interface being operational.

### Problem 2 - PC Cannot Ping Its Gateway

Check:

- PC IP address.
    
- Subnet mask.
    
- Default gateway.
    
- Switch access VLAN.
    
- Router subinterface VLAN ID.
    
- Trunk allowed VLAN list.
    

Useful commands:

```
Switch# show vlan brief
Switch# show interfaces trunk
Router# show ip interface brief
```

### Problem 3 - One VLAN Works but Another Does Not

Check that the affected VLAN:

- Exists on the switch.
    
- Is allowed on the trunk.
    
- Has an operational router subinterface.
    
- Has a correct gateway configured on end devices.
    

### Problem 4 - Native VLAN Mismatch

Check:

```
Switch# show interfaces trunk
```

Check the router configuration:

```
Router# show running-config
```

Verify that both ends use VLAN 999 as the native VLAN.

### Problem 5 - Inter-VLAN Ping Fails

Check:

```
Router# show ip route
Router# show ip interface brief
```

Verify that the router has connected routes for both VLANs.

Also inspect host firewalls and any ACLs.

## 13. Optional - Restrict Guest VLAN Access

A real guest network should not automatically have access to internal departments and servers.

For example, an extended ACL can deny guest traffic to the internal private networks while allowing other destinations.

Example policy (adapt it to the actual network and required services):

```
Router# configure terminal

Router(config)# ip access-list extended GUEST_RESTRICTIONS
Router(config-ext-nacl)# deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255
Router(config-ext-nacl)# deny ip 192.168.50.0 0.0.0.255 10.0.0.0 0.255.255.255
Router(config-ext-nacl)# deny ip 192.168.50.0 0.0.0.255 172.16.0.0 0.15.255.255
Router(config-ext-nacl)# permit ip 192.168.50.0 0.0.0.255 any
Router(config-ext-nacl)# exit

Router(config)# interface gigabitEthernet 0/0.50
Router(config-subif)# ip access-group GUEST_RESTRICTIONS in
Router(config-subif)# end
```

This is an example policy, not a complete enterprise firewall configuration. Review the required DNS, DHCP, internet access and management exceptions before applying it.

Verify:

```
Router# show access-lists
Router# show ip interface gigabitEthernet 0/0.50
```

## 14. Save the Configuration

On the switch:

```
Switch# copy running-config startup-config
```

On the router:

```
Router# copy running-config startup-config
```

Verify both configurations before ending the lab.

## 15. Expected Results

|Test|Expected result|
|---|---|
|PC-ADMIN to gateway|Successful|
|PC-IT to gateway|Successful|
|PC-ADMIN to PC-IT|Successful if routing and host policies permit|
|PC-ADMIN to SERVER-01|Successful if routing and host policies permit|
|Router connected routes|All configured VLAN subnets present|
|Switch trunk|Operational|
|Native VLAN|999 on both ends|
|Guest access to internal networks|Restricted if the optional ACL is applied|

## 16. Lab Completion Checklist

- Verify the switch VLAN configuration.
    
- Connect the router to the switch.
    
- Configure the switch trunk.
    
- Configure router subinterfaces.
    
- Configure the native VLAN consistently.
    
- Configure IP addresses on end devices.
    
- Configure default gateways.
    
- Verify router interfaces.
    
- Verify connected routes.
    
- Ping each VLAN gateway.
    
- Test communication between different VLANs.
    
- Test guest restrictions if configured.
    
- Save the switch configuration.
    
- Save the router configuration.
    
- Document the final topology and addressing.
    

## 17. Key Concepts

|Concept|Explanation|
|---|---|
|VLAN|Logical Layer 2 network|
|Access port|Connects an endpoint to one VLAN|
|Trunk port|Carries traffic for multiple VLANs|
|802.1Q|VLAN tagging protocol|
|Native VLAN|VLAN carried untagged over an 802.1Q trunk|
|Subinterface|Logical interface created on a physical router interface|
|Default gateway|Router address used by a device to reach other networks|
|Inter-VLAN routing|Communication between different IP networks|

## Related Notes

- [[VLAN Segmentation Lab]]
    
- [[My Catalyst 2960+ Switch Configuration]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Ping and Connectivity Tests]]
    
- [[Troubleshoot VLAN Connectivity]]
    
- [[Configure Access Control Lists (ACLs)]]
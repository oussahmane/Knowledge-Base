# VLAN Segmentation Lab

## 1. Lab Overview

### Objective

Configure a segmented network using VLANs on a Cisco Catalyst WS-C2960+48PST-L switch.

The lab demonstrates:

- VLAN creation and naming.
    
- Access-port assignment.
    
- Trunk configuration.
    
- Native VLAN configuration.
    
- Management VLAN setup.
    
- Inter-VLAN communication concepts.
    
- VLAN verification and troubleshooting.
    

### Hardware

|Component|Description|
|---|---|
|Switch|Cisco Catalyst WS-C2960+48PST-L|
|IOS|15.2(4)E8|
|FastEthernet ports|48|
|GigabitEthernet ports|4|
|Terminal|Picocom on Arch Linux|
|Console device|`/dev/ttyUSB0`|
|Console speed|9600 baud|

## 2. Network Segmentation Design

The lab uses the following VLAN architecture:

|VLAN ID|VLAN Name|Purpose|Example subnet|
|---|---|---|---|
|10|MANAGEMENT|Network infrastructure|192.168.10.0/24|
|20|ADMIN|Administration department|192.168.20.0/24|
|30|IT|IT department|192.168.30.0/24|
|40|SERVERS|Servers|192.168.40.0/24|
|50|GUEST|Guest devices|192.168.50.0/24|
|60|PRINTERS|Network printers|192.168.60.0/24|
|99|NET-MGMT|Switch management|192.168.99.0/24|
|999|NATIVE|Native VLAN for trunks|No user subnet planned|
|998|UNUSED_PORTS|Optional unused-port isolation|No user subnet planned|

**Important:** These subnets are an addressing proposal. VLAN creation alone does not assign IP addresses to connected devices or enable communication between VLANs.

## 3. Physical Port Assignment Plan

The following plan preserves the previously observed access-port assignments where possible.

|Interface|VLAN|Department|
|---|---|---|
|Fa0/1–12|20|ADMIN|
|Fa0/13–24|30|IT|
|Fa0/25–36|40|SERVERS|
|Fa0/37–40|50|GUEST|
|Fa0/41–44|60|PRINTERS|
|Fa0/45–48|10|MANAGEMENT|
|Gi0/1|Trunk|Uplink|
|Gi0/2|Trunk|Optional second uplink|
|Gi0/3–4|Unassigned|Verify before use|

This is a proposed complete lab layout, not a confirmed physical cabling map.

Before assigning ports, identify connected devices and verify that the proposed interface ranges are safe to configure.

## 4. Network Topology

Example logical topology:

```
                  Router / Layer 3 Device
                           |
                        Trunk Link
                           |
                    Gi0/1 - SWITCH
                    Catalyst 2960+
                           |
       +-------------------+-------------------+
       |                   |                   |
   VLAN 20              VLAN 30             VLAN 40
    ADMIN                 IT                SERVERS
       |                   |                   |
   PC-ADMIN             PC-IT              SERVER-01

       +-------------------+-------------------+
       |                   |
    VLAN 50             VLAN 60
    GUEST               PRINTERS
       |                   |
   PC-GUEST           PRINTER-01

                    VLAN 99
                   NET-MGMT
                       |
                 Switch Management
```

The 2960+ is a Layer 2 switch. Inter-VLAN routing requires a router or a Layer 3 device.

## 5. Step 1 - Verify the Factory-Default State

Connect to the switch:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

Enter privileged EXEC mode:

```
Switch> enable
```

Inspect the switch:

```
Switch# show version
Switch# show vlan brief
Switch# show interfaces status
Switch# show ip interface brief
```

Confirm that the switch is in the expected state before proceeding.

## 6. Step 2 - Create the VLANs

Enter global configuration mode:

```
Switch# configure terminal
```

Create the VLANs:

```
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
Switch(config-vlan)# exit

Switch(config)# vlan 998
Switch(config-vlan)# name UNUSED_PORTS
Switch(config-vlan)# exit
```

Exit configuration mode:

```
Switch(config)# end
```

Verify:

```
Switch# show vlan brief
```

Expected VLANs include 10, 20, 30, 40, 50, 60, 99, 998 and 999.

## 7. Step 3 - Assign Access Ports

### ADMIN - VLAN 20

```
Switch# configure terminal

Switch(config)# interface range fastEthernet 0/1 - 12
Switch(config-if-range)# description ADMIN_DEPARTMENT
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit
```

### IT - VLAN 30

```
Switch(config)# interface range fastEthernet 0/13 - 24
Switch(config-if-range)# description IT_DEPARTMENT
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit
```

### SERVERS - VLAN 40

```
Switch(config)# interface range fastEthernet 0/25 - 36
Switch(config-if-range)# description SERVER_NETWORK
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 40
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit
```

### GUEST - VLAN 50

```
Switch(config)# interface range fastEthernet 0/37 - 40
Switch(config-if-range)# description GUEST_NETWORK
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 50
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit
```

### PRINTERS - VLAN 60

```
Switch(config)# interface range fastEthernet 0/41 - 44
Switch(config-if-range)# description PRINTER_NETWORK
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 60
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit
```

### MANAGEMENT - VLAN 10

```
Switch(config)# interface range fastEthernet 0/45 - 48
Switch(config-if-range)# description NETWORK_INFRASTRUCTURE
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# no shutdown
Switch(config-if-range)# exit

Switch(config)# end
```

Verify:

```
Switch# show vlan brief
Switch# show interfaces status
```

## 8. Step 4 - Configure the Native VLAN

VLAN 999 is reserved for the native VLAN on trunk links.

The VLAN must exist before configuring the trunk.

Verify:

```
Switch# show vlan id 999
```

The native VLAN must match on both ends of every trunk.

## 9. Step 5 - Configure the Trunk Uplink

Assume Gi0/1 is connected to a router or another switch.

**Verify the physical connection before applying this configuration.**

```
Switch# configure terminal

Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# description UPLINK_TO_ROUTER
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk native vlan 999
Switch(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,99,999
Switch(config-if)# no shutdown
Switch(config-if)# end
```

VLAN 998 is not included because it is intended only for unused access ports.

Verify:

```
Switch# show interfaces trunk
Switch# show interfaces gigabitEthernet 0/1 switchport
```

Configure the connected device with compatible trunk settings.

## 10. Step 6 - Configure Switch Management

VLAN 99 is the dedicated management VLAN.

Configure the switch management SVI:

```
Switch# configure terminal

Switch(config)# interface vlan 99
Switch(config-if)# ip address 192.168.99.2 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit

Switch(config)# ip default-gateway 192.168.99.1

Switch(config)# end
```

The gateway address is an example. It must exist on the connected router or Layer 3 device.

Verify:

```
Switch# show ip interface brief
```

The SVI must have an active VLAN 99 member port or trunk in a forwarding state to become operational.

## 11. Step 7 - Configure IP Addresses on Test Devices

Assign an IP address to each test device in the corresponding subnet.

|Device|VLAN|Example IP|Subnet mask|Gateway|
|---|---|---|---|---|
|PC-ADMIN|20|192.168.20.10|255.255.255.0|192.168.20.1|
|PC-IT|30|192.168.30.10|255.255.255.0|192.168.30.1|
|SERVER-01|40|192.168.40.10|255.255.255.0|192.168.40.1|
|PC-GUEST|50|192.168.50.10|255.255.255.0|192.168.50.1|
|PRINTER-01|60|192.168.60.10|255.255.255.0|192.168.60.1|
|Switch|99|192.168.99.2|255.255.255.0|192.168.99.1|

These are example addresses, not addresses automatically assigned by the switch.

## 12. Step 8 - Configure Inter-VLAN Routing

The Catalyst 2960+ is a Layer 2 switch and does not provide the normal inter-VLAN routing functionality of a Layer 3 switch.

To enable communication between VLANs, configure a router or Layer 3 device.

A router-on-a-stick topology uses one physical router interface with multiple 802.1Q subinterfaces.

Example router configuration:

```
Router# configure terminal

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface gigabitEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gigabitEthernet 0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gigabitEthernet 0/0.40
Router(config-subif)# encapsulation dot1Q 40
Router(config-subif)# ip address 192.168.40.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gigabitEthernet 0/0.50
Router(config-subif)# encapsulation dot1Q 50
Router(config-subif)# ip address 192.168.50.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gigabitEthernet 0/0.60
Router(config-subif)# encapsulation dot1Q 60
Router(config-subif)# ip address 192.168.60.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gigabitEthernet 0/0.99
Router(config-subif)# encapsulation dot1Q 99
Router(config-subif)# ip address 192.168.99.1 255.255.255.0
Router(config-subif)# exit

Router(config)# end
```

The router's physical interface must connect to the switch trunk. Configure VLAN 10 similarly if it needs a gateway.

For this example, VLAN 999 is the native VLAN. If the router uses an untagged native subinterface, configure the corresponding native VLAN consistently on both ends.

**Security note:** Routing enables communication between VLANs, but it does not automatically isolate departments. Apply router ACLs or firewall policies to control which VLANs can communicate.

## 13. Step 9 - Verify VLAN Segmentation

### Verify VLANs

```
Switch# show vlan brief
```

### Verify Trunks

```
Switch# show interfaces trunk
```

### Verify Access Ports

```
Switch# show interfaces status
```

### Verify Port Configuration

```
Switch# show interfaces fastEthernet 0/1 switchport
```

### Verify MAC Address Learning

```
Switch# show mac address-table dynamic
```

### Verify Spanning Tree

```
Switch# show spanning-tree
```

## 14. Step 10 - Connectivity Tests

### Test Within the Same VLAN

Connect two devices to access ports in VLAN 20.

Assign addresses in the same subnet.

From PC-ADMIN:

```
ping 192.168.20.11
```

Expected result: successful communication if both devices are correctly connected and configured.

### Test Between Different VLANs

From PC-ADMIN:

```
ping 192.168.30.10
```

Without inter-VLAN routing, communication between these different IP subnets will not work.

With a router or Layer 3 device configured correctly, communication may succeed, subject to routing and security policies.

### Test Management Gateway

From the switch:

```
Switch# ping 192.168.99.1
```

This tests management-network connectivity.

## 15. Step 11 - Isolate Unused Ports

After identifying genuinely unused interfaces, assign them to VLAN 998 and shut them down.

Example:

```
Switch# configure terminal

Switch(config)# interface range fastEthernet 0/45 - 48
Switch(config-if-range)# description UNUSED_PORT
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 998
Switch(config-if-range)# shutdown
Switch(config-if-range)# end
```

**Warning:** The example range overlaps with the proposed VLAN 10 assignment. Do not apply it blindly. Replace it with verified unused interfaces.

Verify:

```
Switch# show interfaces status
Switch# show vlan brief
```

## 16. Expected Results

|Test|Expected result|
|---|---|
|VLAN creation|All intended VLANs appear|
|Access-port assignment|Ports appear under their assigned VLANs|
|Trunk operation|Intended VLANs are allowed and active|
|Native VLAN|VLAN 999 configured consistently|
|Same-VLAN communication|Works with correct IP configuration|
|Inter-VLAN communication|Requires routing|
|Management access|Works when VLAN 99 and gateway are operational|
|Unused-port isolation|Verified unused ports are disabled|

## 17. Troubleshooting

### VLAN Does Not Exist

```
Switch# show vlan brief
```

Create the missing VLAN if necessary.

### Access Port Is in the Wrong VLAN

```
Switch# show interfaces fastEthernet 0/1 switchport
```

Correct it:

```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
```

### Trunk Is Not Operational

```
Switch# show interfaces trunk
Switch# show interfaces gigabitEthernet 0/1 switchport
```

Check both ends, allowed VLANs, native VLAN and physical link status.

### Management SVI Is Down

```
Switch# show ip interface brief
Switch# show vlan id 99
Switch# show interfaces status
```

Check that VLAN 99 has an active member port or forwarding trunk.

### Devices Cannot Communicate Between VLANs

Check:

- Device IP addresses and subnet masks.
    
- Default gateway settings.
    
- Router subinterfaces.
    
- Trunk configuration.
    
- Routing policies and ACLs.
    
- Firewall rules.
    

## 18. Save the Configuration

When the lab configuration is verified:

```
Switch# copy running-config startup-config
```

Verify:

```
Switch# show startup-config
```

Remember that the VLAN database may be stored separately in `flash:vlan.dat`.

## 19. Lab Completion Checklist

- Inspect the factory-default switch.
    
- Create VLANs 10, 20, 30, 40, 50, 60, 99 and 999.
    
- Create optional VLAN 998.
    
- Assign verified access ports.
    
- Configure the trunk uplink.
    
- Configure native VLAN 999.
    
- Configure management SVI VLAN 99.
    
- Configure test-device IP addresses.
    
- Configure inter-VLAN routing on an external Layer 3 device if required.
    
- Verify VLAN and trunk operation.
    
- Test same-VLAN communication.
    
- Test inter-VLAN communication where routing is available.
    
- Isolate verified unused ports.
    
- Save the configuration.
    
- Document the final physical port assignments.
    

## Related Notes

- [[My Catalyst 2960+ Switch Configuration]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Verify VLAN Configuration]]
    
- [[Troubleshoot VLAN Connectivity]]
    
- [[Troubleshoot Trunk Ports]]
    
- [[Ping and Connectivity Tests]]
    
- [[Configure Spanning Tree Protocol]]
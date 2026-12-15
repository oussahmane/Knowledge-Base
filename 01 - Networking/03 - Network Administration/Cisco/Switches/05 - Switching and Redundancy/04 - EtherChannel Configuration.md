# EtherChannel Configuration

## 1. Objective

Learn how to configure EtherChannel on Cisco Catalyst switches.

EtherChannel combines multiple physical Ethernet links into one logical link called a **Port-Channel**.

It provides:

- Increased aggregate bandwidth.
    
- Link redundancy.
    
- Load balancing across physical links.
    
- Simplified STP management.
    

If one physical link fails, the remaining operational links can continue carrying traffic, provided the EtherChannel remains operational.

## 2. How EtherChannel Works

Instead of treating each physical connection separately, EtherChannel groups them into one logical interface.

Example topology:

```
       SW1                         SW2
        |                            |
     Gi0/1 ---------------------- Gi0/1
        |                            |
     Gi0/2 ---------------------- Gi0/2
        |                            |
        +-------- Port-Channel 1 ----+
```

Two physical GigabitEthernet links form one logical Port-Channel interface.

The logical interface is:

```
Port-channel 1
```

STP sees the EtherChannel as one logical link instead of separate physical links.

## 3. EtherChannel Protocols

Cisco switches support two common negotiation protocols:

|Protocol|Description|
|---|---|
|PAgP|Cisco proprietary EtherChannel negotiation protocol|
|LACP|IEEE 802.3ad / 802.1AX standard negotiation protocol|
|Static|EtherChannel configured manually without negotiation|

### 3.1 PAgP Modes

|Mode|Description|
|---|---|
|desirable|Actively negotiates EtherChannel|
|auto|Passively waits for negotiation|

Compatible combinations:

|SW1|SW2|Result|
|---|---|---|
|desirable|desirable|Forms|
|desirable|auto|Forms|
|auto|auto|Does not form|

### 3.2 LACP Modes

|Mode|Description|
|---|---|
|active|Actively sends LACP negotiation messages|
|passive|Waits for LACP negotiation messages|

Compatible combinations:

|SW1|SW2|Result|
|---|---|---|
|active|active|Forms|
|active|passive|Forms|
|passive|passive|Does not form|

### 3.3 Static Mode

Static EtherChannel does not use PAgP or LACP negotiation.

The configuration uses:

```
channel-group 1 mode on
```

Both switches must be configured consistently.

**Recommendation:** Prefer LACP when interoperability and standards-based negotiation are important.

## 4. EtherChannel Requirements

Before configuring EtherChannel, ensure that the physical interfaces have compatible configurations.

Important requirements:

- Interfaces must have compatible speeds and duplex settings.
    
- Interfaces must have matching Layer 2 or Layer 3 configurations.
    
- Access ports must belong to the same access VLAN.
    
- Trunk ports must have matching trunk settings.
    
- Native VLAN configurations must match.
    
- Allowed VLAN lists must match.
    
- The same channel-group number must be used for the intended bundle.
    

Incorrect configurations can prevent EtherChannel formation.

## 5. Configure EtherChannel Using LACP

Example topology:

```
SW1                         SW2
Gi0/1 -------------------- Gi0/1
Gi0/2 -------------------- Gi0/2
       EtherChannel 1
```

We will combine Gi0/1 and Gi0/2 into Port-Channel 1.

### 5.1 Configure SW1

```
enable
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode active
exit

interface port-channel 1
description LACP_TRUNK_TO_SW2
switchport mode trunk

end
copy running-config startup-config
```

### 5.2 Configure SW2

```
enable
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode active
exit

interface port-channel 1
description LACP_TRUNK_TO_SW1
switchport mode trunk

end
copy running-config startup-config
```

Both switches now actively negotiate LACP.

**Important:** The physical links must be connected to their corresponding ports, and both ends must have compatible configurations.

## 6. Configure Allowed VLANs and Native VLAN

For a trunk EtherChannel, configure the trunk parameters consistently.

Example on SW1 and SW2:

```
configure terminal

interface port-channel 1
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999

end
```

Verify:

```
show interfaces trunk
```

The Port-Channel should appear as a trunk.

The physical member interfaces should have compatible settings with the logical Port-Channel.

## 7. Configure EtherChannel Using PAgP

PAgP is Cisco proprietary.

Example using Gi0/1 and Gi0/2.

**SW1:**

```
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode desirable

end
```

**SW2:**

```
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode auto

end
```

This combination works because desirable actively negotiates with auto.

Verify:

```
show etherchannel summary
```

## 8. Configure Static EtherChannel

Static EtherChannel does not use a negotiation protocol.

**SW1:**

```
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode on

end
```

**SW2:**

```
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode on

end
```

Both sides must use compatible static configurations.

**Warning:** Static EtherChannel does not negotiate with the neighboring switch. Incorrect configurations can cause connectivity problems or Layer 2 loops.

## 9. Verify EtherChannel Configuration

### Display EtherChannel Summary

```
show etherchannel summary
```

Example:

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------
1      Po1(SU)       LACP        Gi0/1(P) Gi0/2(P)
```

Understanding the output:

|Symbol|Meaning|
|---|---|
|S|Layer 2 EtherChannel|
|U|Port-Channel is in use|
|P|Physical interface successfully bundled|
|D|Interface down|
|I|Standalone interface|
|s|Suspended interface|

### Display EtherChannel Detail

```
show etherchannel 1 detail
```

### Display Port-Channel Interface

```
show interfaces port-channel 1
```

### Display LACP Neighbors

```
show lacp neighbor
```

### Display Trunk Interfaces

```
show interfaces trunk
```

### Display STP Information

```
show spanning-tree
```

## 10. EtherChannel Load Balancing

EtherChannel distributes traffic across member links using a load-balancing algorithm.

Depending on the switch platform and configuration, traffic distribution can use:

- Source MAC address.
    
- Destination MAC address.
    
- Source and destination MAC addresses.
    
- IP addresses.
    
- Layer 4 port information, where supported.
    

Configure source and destination IP load balancing:

```
configure terminal
port-channel load-balance src-dst-ip
end
```

Display the current method:

```
show etherchannel load-balance
```

**Important:** Load balancing generally operates per traffic flow, not by dividing every individual packet equally across all physical links. A single flow may use only one member link.

## 11. Troubleshooting EtherChannel

|Problem|Possible cause|Solution|
|---|---|---|
|Port-Channel does not form|Incompatible negotiation modes|Check LACP or PAgP modes|
|Member interface suspended|Incompatible port configuration|Compare VLAN, trunk and speed settings|
|Interface remains standalone|Channel-group mismatch|Verify channel-group configuration|
|Trunk VLAN traffic fails|Allowed VLAN mismatch|Compare allowed VLAN lists|
|Native VLAN mismatch|Different native VLAN settings|Configure matching native VLANs|
|Only one link bundled|Other member link has a problem|Inspect physical links and interface settings|
|Port-Channel is down|No operational member links|Check cables and interface status|

Useful troubleshooting commands:

```
show etherchannel summary
show etherchannel detail
show etherchannel 1 detail
show interfaces status
show interfaces trunk
show lacp neighbor
show running-config
show logging
```

## 12. Remove EtherChannel Configuration

To remove a physical interface from an EtherChannel:

```
configure terminal
interface gigabitEthernet 0/1
no channel-group 1
end
```

To remove the Port-Channel interface configuration:

```
configure terminal
no interface port-channel 1
end
```

Before removing an EtherChannel, verify that doing so will not interrupt important network connectivity.

Save changes:

```
copy running-config startup-config
```

## 13. Best Practices

- Prefer LACP for standards-based negotiation.
    
- Use consistent configurations on both switches.
    
- Verify physical cabling before creating the bundle.
    
- Ensure trunk VLAN lists match.
    
- Ensure native VLAN settings match.
    
- Avoid mixing incompatible interface speeds or duplex settings.
    
- Monitor EtherChannel member interfaces.
    
- Verify the Port-Channel before relying on it for production traffic.
    
- Do not configure the same physical interface in multiple EtherChannels.
    
- Save the configuration after successful verification.
    

## 14. Practical Lab Exercises

### Exercise 1 — Prepare the Interfaces

On both switches:

```
configure terminal

interface range gigabitEthernet 0/1 - 2
switchport mode trunk

end
```

### Exercise 2 — Configure LACP on SW1

```
configure terminal

interface range gigabitEthernet 0/1 - 2
channel-group 1 mode active

end
```

### Exercise 3 — Configure LACP on SW2

```
configure terminal

interface range gigabitEthernet 0/1 - 2
channel-group 1 mode active

end
```

### Exercise 4 — Configure Port-Channel

On both switches:

```
configure terminal

interface port-channel 1
description LACP_TRUNK
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999

end
```

### Exercise 5 — Verify EtherChannel

```
show etherchannel summary
show etherchannel 1 detail
show lacp neighbor
show interfaces trunk
```

Confirm that:

- Port-Channel 1 is operational.
    
- Both physical interfaces are bundled.
    
- The protocol is LACP.
    
- Trunk configuration is correct.
    

### Exercise 6 — Test Redundancy

In a controlled lab, disconnect one physical member link.

Verify:

```
show etherchannel summary
```

The Port-Channel should remain operational if at least one member link remains active and the bundle is otherwise healthy.

Reconnect the link and verify that it rejoins the EtherChannel.

### Exercise 7 — Save Configuration

```
copy running-config startup-config
```

## 15. Command Reference

|Command|Purpose|
|---|---|
|`channel-group 1 mode active`|Enable LACP active mode|
|`channel-group 1 mode passive`|Enable LACP passive mode|
|`channel-group 1 mode desirable`|Enable PAgP desirable mode|
|`channel-group 1 mode auto`|Enable PAgP auto mode|
|`channel-group 1 mode on`|Configure static EtherChannel|
|`interface port-channel 1`|Configure logical Port-Channel|
|`show etherchannel summary`|Display EtherChannel summary|
|`show etherchannel detail`|Display EtherChannel details|
|`show lacp neighbor`|Display LACP neighbors|
|`show interfaces port-channel 1`|Inspect logical interface|
|`show etherchannel load-balance`|Display load-balancing method|
|`port-channel load-balance src-dst-ip`|Configure load balancing|
|`no channel-group 1`|Remove an interface from the bundle|

## 16. Related Notes

- [[Configure Spanning Tree Protocol]]
    
- [[Configure Root Bridge]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Create and Name VLANs]]
    
- [[Verify VLAN Configuration]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
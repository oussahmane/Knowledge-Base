# Show Commands Reference

## 1. Overview

Cisco IOS `show` commands allow network administrators to inspect switch configuration, interface status, VLANs, MAC addresses, spanning tree, security features, and network operation.

These commands are read-only: they display information without modifying the configuration.

Basic syntax:

```
show ?
```

Display available show commands.

## 2. Device Information

|Command|Description|
|---|---|
|`show version`|Displays IOS version, model, uptime, and hardware information|
|`show running-config`|Displays the active configuration|
|`show startup-config`|Displays the saved configuration|
|`show inventory`|Displays hardware inventory, if supported|
|`show clock`|Displays the system clock|
|`show users`|Displays active console and remote sessions|
|`show history`|Displays command history|
|`show privilege`|Displays current privilege level|
|`show processes cpu`|Displays CPU utilization, if supported|
|`show memory`|Displays memory information, if supported|

### Useful examples

```
show version
show running-config
show startup-config
show users
show privilege
```

## 3. Interface Commands

|Command|Description|
|---|---|
|`show interfaces`|Displays detailed information about all interfaces|
|`show interfaces status`|Displays interface status, VLAN, speed, and duplex|
|`show ip interface brief`|Displays interface IP addresses and status|
|`show interfaces description`|Displays interface descriptions|
|`show interfaces fa0/1`|Displays detailed information about Fa0/1|
|`show interfaces counters`|Displays interface traffic counters, if supported|
|`show interfaces counters errors`|Displays interface error counters, if supported|

### Useful examples

```
show interfaces status
show ip interface brief
show interfaces description
show interfaces fastEthernet 0/1
show interfaces gigabitEthernet 0/1
```

### Interface status interpretation

|Status|Meaning|
|---|---|
|connected|Physical connection is active|
|notconnect|No active physical connection|
|disabled|Interface is administratively shut down|
|err-disabled|Interface was disabled due to an error or security condition|
|trunk|Interface is operating as a trunk (where displayed)|

## 4. VLAN Commands

|Command|Description|
|---|---|
|`show vlan brief`|Displays VLAN IDs, names, and assigned access ports|
|`show vlan`|Displays detailed VLAN information|
|`show vlan id 20`|Displays information about VLAN 20|
|`show vlan name IT`|Displays information about a VLAN by name|
|`show interfaces vlan 99`|Displays information about SVI VLAN 99|

### Useful examples

```
show vlan brief
show vlan id 20
show vlan id 99
show vlan id 999
```

### VLAN verification checklist

- Confirm that all required VLANs exist.
    
- Verify VLAN names.
    
- Check access port assignments.
    
- Confirm that the native VLAN exists.
    
- Check that unused ports are assigned correctly.
    

## 5. Trunk Commands

|Command|Description|
|---|---|
|`show interfaces trunk`|Displays active trunk interfaces|
|`show interfaces fa0/1 switchport`|Displays switchport mode and VLAN information|
|`show interfaces gi0/1 switchport`|Displays GigabitEthernet switchport information|
|`show running-config`|Displays configured trunk settings|

### Useful examples

```
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show interfaces fastEthernet 0/1 switchport
```

### Important trunk information

Check:

- Operational trunk status.
    
- Encapsulation.
    
- Native VLAN.
    
- Allowed VLANs.
    
- VLANs active and forwarding on the trunk.
    

## 6. MAC Address Table Commands

|Command|Description|
|---|---|
|`show mac address-table`|Displays the MAC address table|
|`show mac address-table dynamic`|Displays dynamically learned MAC addresses|
|`show mac address-table vlan 20`|Displays MAC addresses in VLAN 20|
|`show mac address-table interface fa0/1`|Displays MAC addresses learned on Fa0/1|
|`show mac address-table address 0011.2233.4455`|Searches for a specific MAC address|
|`show mac address-table count`|Displays MAC address table statistics|
|`show mac address-table aging-time`|Displays MAC address aging time|

### Useful examples

```
show mac address-table
show mac address-table dynamic
show mac address-table vlan 20
show mac address-table interface fastEthernet 0/1
show mac address-table count
```

## 7. Spanning Tree Protocol (STP)

|Command|Description|
|---|---|
|`show spanning-tree`|Displays spanning tree information|
|`show spanning-tree summary`|Displays an STP summary|
|`show spanning-tree vlan 20`|Displays STP information for VLAN 20|
|`show spanning-tree root`|Displays root bridge information|
|`show spanning-tree interface fa0/1`|Displays STP information for an interface|
|`show spanning-tree interface fa0/1 detail`|Displays detailed STP interface information|
|`show spanning-tree blockedports`|Displays blocked ports, if supported|

### Useful examples

```
show spanning-tree
show spanning-tree summary
show spanning-tree vlan 20
show spanning-tree root
show spanning-tree interface fastEthernet 0/1 detail
```

### STP information to inspect

- Root Bridge ID.
    
- Root Port.
    
- Designated Ports.
    
- Port roles.
    
- Port states.
    
- Bridge priority.
    
- Forwarding and blocking ports.
    

## 8. EtherChannel Commands

|Command|Description|
|---|---|
|`show etherchannel summary`|Displays EtherChannel groups and status|
|`show etherchannel detail`|Displays detailed EtherChannel information|
|`show etherchannel port-channel`|Displays port-channel information|
|`show interfaces port-channel 1`|Displays Port-Channel1 interface information|
|`show lacp neighbor`|Displays LACP neighbors|
|`show pagp neighbor`|Displays PAgP neighbors|

### Useful examples

```
show etherchannel summary
show etherchannel detail
show lacp neighbor
show interfaces port-channel 1
```

## 9. Port Security Commands

|Command|Description|
|---|---|
|`show port-security`|Displays Port Security status|
|`show port-security interface fa0/1`|Displays security information for Fa0/1|
|`show port-security address`|Displays secure MAC addresses|
|`show running-config`|Displays configured Port Security settings|

### Useful examples

```
show port-security
show port-security interface fastEthernet 0/1
show port-security address
```

Check:

- Port Security enabled.
    
- Maximum secure MAC addresses.
    
- Current secure MAC addresses.
    
- Violation mode.
    
- Violation count.
    

## 10. DHCP Snooping Commands

|Command|Description|
|---|---|
|`show ip dhcp snooping`|Displays DHCP Snooping configuration|
|`show ip dhcp snooping binding`|Displays DHCP Snooping bindings|
|`show ip dhcp snooping statistics`|Displays DHCP Snooping statistics|

### Useful examples

```
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

Check:

- Global DHCP Snooping status.
    
- Protected VLANs.
    
- Trusted interfaces.
    
- DHCP client bindings.
    
- Packet statistics.
    

## 11. SSH and Management Commands

|Command|Description|
|---|---|
|`show ip ssh`|Displays SSH server status and settings|
|`show users`|Displays active sessions|
|`show ip interface brief`|Displays interface IP information|
|`show running-config`|Displays SSH and management configuration|
|`show crypto key mypubkey rsa`|Displays RSA public key information|

### Useful examples

```
show ip ssh
show users
show ip interface brief
show crypto key mypubkey rsa
```

## 12. Routing and Gateway Commands

A Catalyst 2960 is primarily a Layer 2 switch. These commands help inspect its management IP configuration and, where supported, Layer 3 information.

|Command|Description|
|---|---|
|`show ip interface brief`|Displays IP interface status|
|`show running-config`|Displays IP configuration|
|`show ip route`|Displays the IP routing table, if supported and enabled|
|`show arp`|Displays the ARP table|
|`show ip default-gateway`|Displays the configured default gateway, if supported|

### Useful examples

```
show ip interface brief
show arp
show running-config
```

## 13. Logging and Troubleshooting Commands

|Command|Description|
|---|---|
|`show logging`|Displays system log messages|
|`show clock`|Displays system time|
|`show interfaces`|Displays interface errors and counters|
|`show interfaces status`|Displays interface operational status|
|`show processes cpu`|Displays CPU utilization, if supported|
|`show environment`|Displays environmental information, if supported|

### Useful examples

```
show logging
show clock
show interfaces
show interfaces status
```

## 14. Configuration Filtering

Cisco IOS supports filtering command output using pipes.

### Display a specific section

```
show running-config | section interface
```

Displays interface configuration sections.

### Include matching lines

```
show running-config | include hostname
```

Displays lines containing `hostname`.

### Exclude matching lines

```
show running-config | exclude !
```

Excludes lines containing `!`.

### Display output starting at a matching line

```
show running-config | begin line vty
```

Starts displaying output at the VTY section.

### Useful filtering examples

```
show running-config | section line vty
show running-config | section interface
show running-config | include hostname
show running-config | include ip default-gateway
```

## 15. Quick Troubleshooting Reference

|Problem|Commands to use|
|---|---|
|Interface is down|`show interfaces status`, `show interfaces`|
|Incorrect VLAN assignment|`show vlan brief`|
|Trunk not working|`show interfaces trunk`|
|Incorrect native VLAN|`show interfaces trunk`|
|MAC address not learned|`show mac address-table`|
|STP blocking a port|`show spanning-tree`|
|EtherChannel not forming|`show etherchannel summary`|
|Port Security violation|`show port-security interface fa0/1`|
|DHCP clients not receiving addresses|`show ip dhcp snooping`, `show ip dhcp snooping binding`|
|SSH connection failure|`show ip ssh`, `show ip interface brief`, `show users`|
|Configuration not saved|`show startup-config`|

## 16. Essential Commands for Daily Administration

These are the commands worth remembering:

```
show version
show running-config
show startup-config

show interfaces status
show ip interface brief
show interfaces description

show vlan brief
show interfaces trunk

show mac address-table
show mac address-table dynamic

show spanning-tree
show spanning-tree summary

show etherchannel summary

show port-security
show port-security address

show ip dhcp snooping
show ip dhcp snooping binding

show ip ssh
show users
show logging
```

## 17. Command Discovery

If you are unsure about a command or its syntax, use Cisco IOS contextual help.

### Display available commands

```
show ?
```

### Display available interface commands

```
show interfaces ?
```

### Display available VLAN commands

```
show vlan ?
```

### Display available spanning tree commands

```
show spanning-tree ?
```

### Use command completion

Press `Tab` to complete a partially typed command.

Use `?` after a command to display available options.

> Not every command is available on every Cisco model or IOS release. Use contextual help to confirm support on your switch.

## Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Identify Switch Model and IOS Version]]
    
- [[Interface Status and Statistics]]
    
- [[Verify VLAN Configuration]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Configure EtherChannel]]
    
- [[Configure Port Security]]
    
- [[Configure DHCP Snooping (if supported)]]
    
- [[Configure SSH Access]]
    
- [[Save and Backup Switch Configuration]]
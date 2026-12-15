# Verify Switching and MAC Address Table

## 1. Objective

Learn how to verify Layer 2 switching operations and manage the MAC Address Table on a Cisco Catalyst switch.

The MAC Address Table (also called the CAM Table) stores the association between MAC addresses and switch interfaces.

It allows the switch to forward Ethernet frames to the correct destination port.

This note covers:

- MAC address learning.
    
- MAC address table verification.
    
- Dynamic and static MAC addresses.
    
- MAC address table clearing.
    
- MAC address filtering.
    
- Switching troubleshooting.
    

## 2. How a Switch Learns MAC Addresses

A Layer 2 switch learns MAC addresses by examining the source MAC address of incoming Ethernet frames.

The learning process:

1. A frame arrives on a switch interface.
    
2. The switch reads the source MAC address.
    
3. The switch associates that MAC address with the incoming interface and VLAN.
    
4. The switch stores this information in its MAC Address Table.
    
5. When another frame arrives, the switch checks the destination MAC address.
    

### Example

```
PC1                  SW1                  PC2
 |                    |                    |
 |---- Ethernet ------>|                    |
 |                    |                    |
 |              Learns PC1 MAC             |
 |                    |                    |
 |                    |<---- Ethernet -----|
 |                    |              Learns PC2 MAC
```

The switch learns source MAC addresses automatically.

## 3. Display the MAC Address Table

Use:

```
enable
show mac address-table
```

Example output:

```
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  20    0011.2233.4455    DYNAMIC     Fa0/1
  20    0011.2233.4466    DYNAMIC     Fa0/2
  30    0022.3344.5566    DYNAMIC     Fa0/13
  40    0033.4455.6677    DYNAMIC     Fa0/25
```

### Understanding the Output

|Field|Description|
|---|---|
|VLAN|VLAN associated with the MAC address|
|MAC Address|Learned or configured hardware address|
|Type|Dynamic or static|
|Ports|Interface associated with the MAC address|

## 4. Display Dynamic MAC Addresses

Dynamic MAC addresses are learned automatically from incoming Ethernet frames.

Display dynamic entries:

```
show mac address-table dynamic
```

Dynamic entries are removed after their aging timer expires if no frames are received from the corresponding source MAC address.

## 5. Display MAC Addresses for a Specific VLAN

To display MAC addresses learned in VLAN 20:

```
show mac address-table dynamic vlan 20
```

To display entries for VLAN 30:

```
show mac address-table dynamic vlan 30
```

This is useful when troubleshooting a particular department or network segment.

## 6. Display MAC Addresses on a Specific Interface

To identify MAC addresses learned on Fa0/1:

```
show mac address-table interface fastEthernet 0/1
```

This helps identify which devices are communicating through a particular switch port.

## 7. Search for a Specific MAC Address

Use:

```
show mac address-table address 0011.2233.4455
```

Replace the example address with the MAC address you want to find.

This is useful when locating a device in a switched network.

## 8. Display MAC Address Learning Information

To inspect the MAC address table:

```
show mac address-table count
```

This displays MAC address table statistics, including the number of entries.

To display interface information:

```
show interfaces status
```

To inspect a specific interface:

```
show interfaces fastEthernet 0/1
```

## 9. Configure a Static MAC Address

A static MAC address is manually configured and remains in the MAC address table until removed.

Example: Associate MAC address `0011.2233.4455` with Fa0/1 in VLAN 20.

```
configure terminal
mac address-table static 0011.2233.4455 vlan 20 interface fastEthernet 0/1
end
```

Verify:

```
show mac address-table static
```

Or:

```
show mac address-table address 0011.2233.4455
```

### Remove a Static MAC Address

```
configure terminal
no mac address-table static 0011.2233.4455 vlan 20 interface fastEthernet 0/1
end
```

Static MAC entries are useful when a network requires predictable MAC-to-port mappings.

## 10. Configure MAC Address Aging Time

Dynamic MAC addresses are stored temporarily.

The aging timer determines how long a dynamically learned MAC address can remain in the table without being refreshed by traffic.

Display the current aging time:

```
show mac address-table aging-time
```

Configure the aging time to 300 seconds:

```
configure terminal
mac address-table aging-time 300
end
```

The default aging time on many Catalyst switches is 300 seconds.

**Important:** The aging time applies to dynamic MAC address entries, not ordinary static entries.

## 11. Clear Dynamic MAC Address Entries

To remove dynamically learned MAC addresses:

```
clear mac address-table dynamic
```

To clear entries for VLAN 20:

```
clear mac address-table dynamic vlan 20
```

To clear entries learned on Fa0/1:

```
clear mac address-table dynamic interface fastEthernet 0/1
```

Verify:

```
show mac address-table dynamic
```

**Note:** Dynamic MAC addresses will be learned again when devices transmit traffic.

Clearing the MAC table does not erase VLAN configuration or interface configuration.

## 12. Understand Frame Forwarding

A switch uses the destination MAC address to determine where to send an Ethernet frame.

There are three common forwarding behaviors.

### 12.1 Known Unicast

If the destination MAC address exists in the MAC Address Table, the switch forwards the frame through the associated interface.

```
PC1 ---- SW1 ---- PC2
         Fa0/1    Fa0/2

Destination MAC learned on Fa0/2
         |
Frame forwarded only through Fa0/2
```

### 12.2 Unknown Unicast

If the destination MAC address is unknown, the switch floods the frame out eligible ports in the same VLAN, except the port on which the frame arrived.

### 12.3 Broadcast

Broadcast frames are forwarded to eligible ports in the same VLAN, except the incoming port.

Example broadcast destination:

```
FF:FF:FF:FF:FF:FF
```

Broadcast traffic is not forwarded to unrelated VLANs by a normal Layer 2 switch.

## 13. Verify Switching Between Devices

Example network:

|Device|VLAN|IP Address|Switch Port|
|---|---|---|---|
|PC1|20|192.168.20.10|Fa0/1|
|PC2|20|192.168.20.11|Fa0/2|
|PC3|30|192.168.30.10|Fa0/13|

From PC1, test connectivity to PC2:

```
ping 192.168.20.11
```

Then inspect the MAC Address Table:

```
show mac address-table dynamic vlan 20
```

You should see MAC addresses associated with the corresponding interfaces after the devices exchange traffic.

**Important:** Devices in different VLANs require Layer 3 routing to communicate.

## 14. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|MAC address not appearing|Device has not transmitted traffic|Generate traffic and check again|
|MAC address appears on wrong port|Device moved or network topology changed|Trace the connection|
|MAC address repeatedly moves|Possible loop or redundant connectivity issue|Check STP and physical topology|
|Device cannot communicate|Incorrect VLAN assignment|Check `show vlan brief`|
|Unknown unicast flooding|Destination MAC not learned|Check connectivity and MAC table|
|MAC table entries disappear|Aging timer expired|Verify aging time and device traffic|
|Unexpected MAC address|Unauthorized or unexpected device|Identify the device and investigate|

Useful commands:

```
show mac address-table
show mac address-table dynamic
show mac address-table count
show interfaces status
show vlan brief
show spanning-tree
show logging
```

## 15. Best Practices

- Regularly inspect the MAC Address Table.
    
- Use VLANs to separate network segments.
    
- Investigate unexpected MAC address movements.
    
- Use static MAC entries only when necessary.
    
- Monitor MAC address learning on important interfaces.
    
- Combine MAC table monitoring with Port Security.
    
- Investigate switching loops using STP commands.
    
- Document important device MAC addresses.
    

## 16. Command Reference

|Command|Purpose|
|---|---|
|`show mac address-table`|Display the MAC Address Table|
|`show mac address-table dynamic`|Display dynamic MAC entries|
|`show mac address-table static`|Display static MAC entries|
|`show mac address-table vlan 20`|Display entries for VLAN 20|
|`show mac address-table interface fa0/1`|Display entries on an interface|
|`show mac address-table address XXXX.XXXX.XXXX`|Search for a MAC address|
|`show mac address-table count`|Display MAC table statistics|
|`show mac address-table aging-time`|Display aging time|
|`mac address-table aging-time 300`|Configure aging time|
|`clear mac address-table dynamic`|Clear dynamic entries|
|`mac address-table static ...`|Configure a static entry|

## 17. Practical Lab Exercises

### Exercise 1 — Display the MAC Address Table

```
show mac address-table
```

Identify the MAC addresses learned by your switch.

### Exercise 2 — Generate Network Traffic

Connect two PCs to VLAN 20 and test connectivity:

```
ping 192.168.20.11
```

### Exercise 3 — Verify Learned MAC Addresses

```
show mac address-table dynamic vlan 20
```

Identify the ports associated with the PCs.

### Exercise 4 — Find a Device by MAC Address

```
show mac address-table address 0011.2233.4455
```

Replace the example with an actual MAC address from your network.

### Exercise 5 — Inspect Interface MAC Learning

```
show mac address-table interface fastEthernet 0/1
```

### Exercise 6 — Clear Dynamic Entries

```
clear mac address-table dynamic
```

Generate traffic again and observe how the switch relearns MAC addresses.

### Exercise 7 — Verify the MAC Table

```
show mac address-table
```

## 18. Related Notes

- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Configure Port Security]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
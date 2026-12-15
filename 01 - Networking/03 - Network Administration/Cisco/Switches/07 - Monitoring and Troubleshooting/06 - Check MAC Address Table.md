# Check MAC Address Table

## 1. Overview

A MAC Address Table (also called the CAM table or MAC forwarding table) is used by a switch to forward Ethernet frames to the correct destination port.

The switch dynamically learns MAC addresses by examining the source MAC address of incoming frames.

Each learned entry contains information such as:

- MAC address.
    
- VLAN ID.
    
- Interface.
    
- Entry type (dynamic or static).
    

**Example:**

```
MAC Address       VLAN    Type       Ports
0011.2233.4455    20      DYNAMIC    Fa0/1
0011.2233.4466    30      DYNAMIC    Fa0/13
0011.2233.4477    40      DYNAMIC    Fa0/25
```

## 2. Display the Complete MAC Address Table

Use:

```
show mac address-table
```

This displays the MAC addresses learned or configured by the switch.

To display only dynamically learned addresses:

```
show mac address-table dynamic
```

To display static entries:

```
show mac address-table static
```

## 3. Filter MAC Addresses by VLAN

To display MAC addresses belonging to VLAN 20:

```
show mac address-table vlan 20
```

Other examples:

```
show mac address-table vlan 30
show mac address-table vlan 40
show mac address-table vlan 99
```

This helps identify which devices are connected to a particular VLAN.

## 4. Filter MAC Addresses by Interface

To display MAC addresses learned on Fa0/1:

```
show mac address-table interface fastEthernet 0/1
```

For a GigabitEthernet interface:

```
show mac address-table interface gigabitEthernet 0/1
```

This is useful when identifying devices connected to a specific switch port.

## 5. Search for a Specific MAC Address

To find a particular MAC address:

```
show mac address-table address 0011.2233.4455
```

Replace the example address with the MAC address you want to locate.

The result identifies the VLAN and interface associated with that address, if an entry exists.

## 6. Understand Dynamic and Static MAC Addresses

### Dynamic MAC Addresses

Dynamic addresses are automatically learned when devices send frames through the switch.

Example:

```
0011.2233.4455    20    DYNAMIC    Fa0/1
```

Characteristics:

- Learned automatically.
    
- Associated with a VLAN and interface.
    
- Removed after the aging timer expires if traffic is not refreshed.
    

### Static MAC Addresses

Static addresses are manually configured by an administrator.

Example:

```
configure terminal

mac address-table static 0011.2233.4455 vlan 20 interface fastEthernet 0/1

end
```

Static entries do not age out like dynamic entries.

Remove a static entry:

```
configure terminal

no mac address-table static 0011.2233.4455 vlan 20 interface fastEthernet 0/1

end
```

## 7. Check MAC Address Table Statistics

Display the number of MAC address entries:

```
show mac address-table count
```

Check the aging time:

```
show mac address-table aging-time
```

The aging timer controls how long dynamically learned MAC addresses remain in the table without being refreshed.

The default aging time on many Catalyst switches is 300 seconds, but verify the actual value on your device.

## 8. Clear Dynamic MAC Address Entries

To remove dynamically learned MAC addresses:

```
clear mac address-table dynamic
```

To clear entries for a specific VLAN:

```
clear mac address-table dynamic vlan 20
```

To clear entries learned on a specific interface:

```
clear mac address-table dynamic interface fastEthernet 0/1
```

**Important:** Clearing the table does not permanently disable MAC learning. The switch will relearn addresses when devices send traffic again.

Use these commands carefully because clearing entries can temporarily affect forwarding while the table is rebuilt.

## 9. Understand MAC Address Learning

Example network:

```
              +-------------+
              |     SW1     |
              +-------------+
                |         |
              Fa0/1     Fa0/2
                |         |
               PC1       PC2
             VLAN 20   VLAN 20
```

Suppose PC1 sends a frame to PC2.

The switch:

1. Receives the frame on Fa0/1.
    
2. Reads the source MAC address of PC1.
    
3. Learns PC1's MAC address on Fa0/1 in VLAN 20.
    
4. Checks the destination MAC address.
    
5. Forwards the frame through the appropriate port if the destination is known.
    

If the destination MAC is unknown, the switch floods the frame to other eligible ports in the same VLAN, except the incoming port.

## 10. Troubleshoot MAC Address Learning

### Problem 1: MAC Address Is Missing

Check:

```
show mac address-table
show interfaces status
show vlan brief
```

Possible causes:

- Device is disconnected.
    
- Interface is disabled.
    
- Wrong VLAN assignment.
    
- Device has not transmitted traffic.
    
- Port Security restrictions.
    

Generate traffic from the connected device and check again.

### Problem 2: MAC Address Appears on the Wrong Port

Check:

```
show mac address-table address 0011.2233.4455
```

Possible causes:

- Incorrect cabling.
    
- Device moved to another port.
    
- Multiple switches or intermediate devices.
    
- Layer 2 loop or MAC address flapping.
    

### Problem 3: MAC Address Keeps Moving Between Ports

This behavior is called MAC address flapping.

Check system logs:

```
show logging
```

Investigate:

- Switching loops.
    
- Redundant links.
    
- Incorrect EtherChannel configuration.
    
- Unexpected connections.
    
- Physical topology.
    

### Problem 4: Too Many MAC Addresses on a Port

Check Port Security:

```
show port-security interface fastEthernet 0/1
```

Check secure MAC addresses:

```
show port-security address
```

The configured maximum number of secure MAC addresses may be preventing additional devices from communicating.

## 11. Verify MAC Address Learning Across Trunks

A trunk can carry traffic for multiple VLANs between switches.

Check:

```
show interfaces trunk
```

Display MAC addresses learned on a trunk:

```
show mac address-table interface gigabitEthernet 0/1
```

Check a specific VLAN:

```
show mac address-table vlan 20
```

Verify:

- The trunk is operational.
    
- The VLAN is allowed.
    
- The VLAN exists.
    
- The expected MAC addresses are learned.
    

## 12. Complete Command Reference

|Command|Description|
|---|---|
|`show mac address-table`|Displays all MAC address entries|
|`show mac address-table dynamic`|Displays dynamic entries|
|`show mac address-table static`|Displays static entries|
|`show mac address-table vlan 20`|Filters entries by VLAN|
|`show mac address-table interface fa0/1`|Filters entries by interface|
|`show mac address-table address xxxx.xxxx.xxxx`|Searches for a MAC address|
|`show mac address-table count`|Displays table statistics|
|`show mac address-table aging-time`|Displays aging time|
|`clear mac address-table dynamic`|Clears dynamic entries|

## 13. Lab Exercise

### Objective

Identify connected devices using the MAC address table.

### Topology

```
              +-------------+
              |     SW1     |
              +-------------+
                |         |
              Fa0/1     Fa0/2
                |         |
               PC1       PC2
             VLAN 20   VLAN 20
```

### Tasks

1. Connect PC1 to Fa0/1.
    
2. Connect PC2 to Fa0/2.
    
3. Assign both ports to VLAN 20.
    
4. Generate traffic between the PCs.
    
5. Display the MAC address table.
    
6. Filter entries by VLAN 20.
    
7. Identify which MAC address belongs to each port.
    
8. Clear dynamic entries.
    
9. Generate traffic again.
    
10. Observe how the switch relearns MAC addresses.
    

### Commands

```
show mac address-table
show mac address-table dynamic
show mac address-table vlan 20
show mac address-table interface fastEthernet 0/1
show mac address-table count
clear mac address-table dynamic
```

### Expected result

The switch should learn both PCs' MAC addresses in VLAN 20 and associate each address with its respective interface.

## 14. Best Practices

- Monitor MAC address learning regularly.
    
- Investigate unexpected MAC address movements.
    
- Verify VLAN assignments when troubleshooting.
    
- Use static MAC entries only when necessary.
    
- Monitor Port Security violations.
    
- Check trunk configuration when devices are connected through multiple switches.
    
- Avoid clearing the entire table unnecessarily.
    
- Document important network devices and their MAC addresses.
    

## Related Notes

- [[Verify Switching and MAC Address Table]]
    
- [[Interface Status and Statistics]]
    
- [[Configure Port Security]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Troubleshoot VLAN Connectivity]]
    
- [[Troubleshoot Trunk Ports]]
    
- [[Troubleshoot Spanning Tree]]
    
- [[Show Commands Reference]]
    
- [[Save and Backup Switch Configuration]]
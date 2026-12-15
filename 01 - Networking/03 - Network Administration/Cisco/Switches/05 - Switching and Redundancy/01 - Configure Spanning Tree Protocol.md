# Configure Spanning Tree Protocol (STP)

## 1. Objective

Learn how to configure and manage Spanning Tree Protocol (STP) on Cisco Catalyst switches.

STP is a Layer 2 protocol that prevents switching loops in networks with redundant links.

It creates a loop-free logical topology by blocking redundant paths while keeping them available as backups.

## 2. Why Spanning Tree Protocol Is Important

Redundant links improve network availability, but they can create Layer 2 switching loops.

Without STP, switching loops can cause:

- Broadcast storms.
    
- Multiple copies of Ethernet frames.
    
- MAC address table instability.
    
- Network congestion.
    
- Network outages.
    

STP prevents these problems by selecting a loop-free path through the network.

## 3. How STP Works

STP uses Bridge Protocol Data Units (BPDUs) to exchange information between switches.

The protocol performs several operations:

1. Elects a Root Bridge.
    
2. Determines the best path toward the Root Bridge.
    
3. Selects Root Ports and Designated Ports.
    
4. Places redundant paths into a blocking state to prevent loops.
    

### Important STP Terminology

|Term|Description|
|---|---|
|Root Bridge|The central reference switch in the STP topology|
|Root Port|The best path toward the Root Bridge on a non-root switch|
|Designated Port|The port selected to forward traffic for a network segment|
|Alternate Port|A backup path toward the Root Bridge|
|BPDU|Bridge Protocol Data Unit exchanged between switches|
|Bridge ID|Switch priority combined with its MAC address|
|Path Cost|Metric used to determine the best path to the Root Bridge|

## 4. STP Port States

In classic IEEE 802.1D STP, ports use the following states:

|State|Description|
|---|---|
|Blocking|Does not forward user traffic or learn MAC addresses; receives BPDUs|
|Listening|Processes BPDUs but does not forward user traffic or learn MAC addresses|
|Learning|Learns MAC addresses but does not forward user traffic|
|Forwarding|Forwards user traffic and learns MAC addresses|
|Disabled|Port is not participating in STP|

**Note:** RSTP uses different port states: Discarding, Learning and Forwarding.

## 5. Display the Current STP Configuration

To display the spanning-tree information:

```
enable
show spanning-tree
```

Display the Root Bridge information:

```
show spanning-tree root
```

Display STP information for a specific VLAN:

```
show spanning-tree vlan 20
```

Display the STP configuration for all VLANs:

```
show spanning-tree summary
```

## 6. Configure STP Mode

Cisco Catalyst switches support different STP modes.

Common modes include:

|Mode|Description|
|---|---|
|PVST+|Runs a separate STP instance per VLAN|
|Rapid PVST+|Runs rapid spanning tree per VLAN|
|MST|Maps multiple VLANs to a smaller number of spanning-tree instances|

Your Catalyst 2960 supports PVST+, Rapid PVST+ and MST.

### 6.1 Configure PVST+

```
configure terminal
spanning-tree mode pvst
end
```

### 6.2 Configure Rapid PVST+

```
configure terminal
spanning-tree mode rapid-pvst
end
```

### 6.3 Configure MST

```
configure terminal
spanning-tree mode mst
end
```

**Recommendation:** Rapid PVST+ is a practical choice for many small and medium Cisco networks because it provides faster convergence than traditional 802.1D STP.

Do not change the STP mode on a production network without checking compatibility and planning the transition.

## 7. Elect the Root Bridge

The Root Bridge is the reference switch for a spanning-tree instance.

STP elects the switch with the lowest Bridge ID.

The Bridge ID consists of:

- Bridge priority.
    
- MAC address.
    

If priorities are equal, the lowest MAC address wins.

### 7.1 Display the Current Root Bridge

```
show spanning-tree root
```

### 7.2 Configure a Switch as Root Bridge

To make SW1 the preferred Root Bridge for VLAN 20:

```
configure terminal
spanning-tree vlan 20 root primary
end
```

For VLANs 10, 20, 30, 40, 50, 60 and 99:

```
configure terminal
spanning-tree vlan 10,20,30,40,50,60,99 root primary
end
```

The `root primary` macro adjusts the switch priority to make it the preferred root.

### 7.3 Configure a Secondary Root Bridge

On another switch:

```
configure terminal
spanning-tree vlan 20 root secondary
end
```

This makes the switch a backup root candidate with a priority normally lower than the default priority but higher than the primary root's priority.

## 8. Configure STP Priority Manually

The default STP bridge priority is 32768.

Lower values are preferred.

Example: Configure priority 24576 for VLAN 20:

```
configure terminal
spanning-tree vlan 20 priority 24576
end
```

Priority values are configured in increments of 4096.

Common values:

|Priority|Meaning|
|---|---|
|0|Highest preference|
|4096|Very high preference|
|8192|High preference|
|16384|Higher preference than default|
|24576|Preferred over default|
|32768|Default|
|36864|Lower preference|
|61440|Lowest configurable priority|

Verify:

```
show spanning-tree vlan 20
```

**Important:** Priority changes affect Root Bridge election. Always plan which switch should be the primary and secondary root.

## 9. Configure PortFast

PortFast allows an edge port to enter the forwarding state immediately instead of waiting through traditional STP listening and learning stages.

It is intended for ports connected to end devices, such as:

- Desktop computers.
    
- Printers.
    
- Servers.
    
- Other endpoint devices.
    

Enable PortFast on one access port:

```
configure terminal
interface fastEthernet 0/1
spanning-tree portfast
end
```

Enable PortFast on a range of access ports:

```
configure terminal
interface range fastEthernet 0/1 - 12
spanning-tree portfast
end
```

Verify:

```
show spanning-tree interface fastEthernet 0/1 detail
```

**Security note:** Never enable PortFast on ordinary switch-to-switch links or other links where a switching loop could be introduced.

## 10. Configure BPDU Guard

BPDU Guard protects PortFast-enabled edge ports.

If a BPDU is received on a BPDU Guard-enabled interface, the switch places the interface into an error-disabled state.

Enable BPDU Guard on one interface:

```
configure terminal
interface fastEthernet 0/1
spanning-tree bpduguard enable
end
```

Enable BPDU Guard globally for PortFast-enabled interfaces:

```
configure terminal
spanning-tree portfast bpduguard default
end
```

Verify:

```
show spanning-tree summary
show running-config
```

**Important:** Use BPDU Guard on edge ports connected to end devices. Do not apply it indiscriminately to switch-to-switch trunk links.

## 11. Configure Root Guard

Root Guard prevents an interface from becoming a Root Port if superior BPDUs are received.

It helps protect the intended Root Bridge placement.

Configure Root Guard:

```
configure terminal
interface fastEthernet 0/24
spanning-tree guard root
end
```

If superior BPDUs are received, the port enters a root-inconsistent state until the condition is resolved.

Verify:

```
show spanning-tree inconsistentports
```

Use Root Guard on designated ports where another switch should not become the Root Bridge through that connection.

## 12. Verify STP Configuration

Display spanning-tree information:

```
show spanning-tree
```

Display information for VLAN 20:

```
show spanning-tree vlan 20
```

Display the Root Bridge:

```
show spanning-tree root
```

Display STP mode and summary:

```
show spanning-tree summary
```

Display a specific interface:

```
show spanning-tree interface fastEthernet 0/1 detail
```

Display inconsistent ports:

```
show spanning-tree inconsistentports
```

Check switch logs:

```
show logging
```

## 13. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Unexpected Root Bridge|Incorrect priority configuration|Check bridge priorities|
|Port is blocking|STP selected another path to prevent a loop|Inspect the topology and STP roles|
|BPDU Guard disables a port|BPDU received on an edge port|Investigate the connected device|
|Root-inconsistent port|Superior BPDU received on a Root Guard interface|Check the neighboring switch|
|Network convergence is slow|Traditional STP is being used|Evaluate Rapid PVST+|
|Switching loop|STP disabled or incorrectly configured|Check STP operation and topology|

Useful commands:

```
show spanning-tree
show spanning-tree root
show spanning-tree summary
show spanning-tree inconsistentports
show interfaces status
show logging
```

## 14. Practical Lab Example

### Topology

```
             SW1
          (Root Bridge)
           /       \
          /         \
        SW2---------SW3
```

Three switches are connected with redundant links.

STP selects a loop-free topology and blocks a redundant path.

### Exercise 1 — Configure Rapid PVST+

On all switches:

```
configure terminal
spanning-tree mode rapid-pvst
end
```

### Exercise 2 — Configure SW1 as Root Bridge

On SW1:

```
configure terminal
spanning-tree vlan 10,20,30,40,50,60,99 root primary
end
```

### Exercise 3 — Configure SW2 as Secondary Root

On SW2:

```
configure terminal
spanning-tree vlan 10,20,30,40,50,60,99 root secondary
end
```

### Exercise 4 — Verify Root Bridge Election

On each switch:

```
show spanning-tree root
show spanning-tree vlan 20
```

Confirm that SW1 is the Root Bridge for VLAN 20.

### Exercise 5 — Configure PortFast and BPDU Guard

On end-device access ports only:

```
configure terminal
interface range fastEthernet 0/1 - 12
spanning-tree portfast
spanning-tree bpduguard enable
end
```

### Exercise 6 — Verify STP

```
show spanning-tree summary
show spanning-tree
show spanning-tree inconsistentports
```

### Exercise 7 — Save Configuration

```
copy running-config startup-config
```

## 15. Best Practices

- Use Rapid PVST+ when appropriate for the network design.
    
- Explicitly choose primary and secondary Root Bridges.
    
- Use PortFast on end-device access ports.
    
- Enable BPDU Guard on edge ports.
    
- Use Root Guard where appropriate to protect Root Bridge placement.
    
- Never disable STP on a switched network with redundant links.
    
- Do not enable PortFast indiscriminately on switch-to-switch connections.
    
- Monitor STP topology changes.
    
- Verify STP operation after configuration changes.
    

## 16. Command Reference

|Command|Purpose|
|---|---|
|`show spanning-tree`|Display STP information|
|`show spanning-tree vlan 20`|Display STP for VLAN 20|
|`show spanning-tree root`|Display Root Bridge information|
|`show spanning-tree summary`|Display STP summary|
|`spanning-tree mode rapid-pvst`|Enable Rapid PVST+|
|`spanning-tree vlan 20 root primary`|Configure preferred Root Bridge|
|`spanning-tree vlan 20 root secondary`|Configure secondary Root Bridge|
|`spanning-tree vlan 20 priority 24576`|Set bridge priority|
|`spanning-tree portfast`|Enable PortFast on an interface|
|`spanning-tree bpduguard enable`|Enable BPDU Guard|
|`spanning-tree guard root`|Enable Root Guard|
|`show spanning-tree inconsistentports`|Display inconsistent STP ports|

## 17. Related Notes

- [[Create and Name VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Verify VLAN Configuration]]
    
- [[Configure Port Security]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
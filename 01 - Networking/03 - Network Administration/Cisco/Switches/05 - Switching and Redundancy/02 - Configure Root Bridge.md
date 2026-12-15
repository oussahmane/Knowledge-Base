# Configure Root Bridge

## 1. Objective

Learn how to configure a Cisco switch as the Root Bridge using Spanning Tree Protocol (STP).

The Root Bridge is the central reference point of an STP topology. Other switches calculate their best paths toward it to create a loop-free Layer 2 network.

Choosing the correct Root Bridge helps control traffic paths and maintain predictable network behavior.

## 2. How Root Bridge Election Works

STP automatically elects a Root Bridge based on the lowest Bridge ID.

The Bridge ID consists of:

- Bridge Priority.
    
- Switch MAC Address.
    

The election follows these rules:

1. The switch with the lowest Bridge Priority wins.
    
2. If priorities are equal, the switch with the lowest MAC address wins.
    

The default bridge priority is **32768**.

A lower priority gives a switch a better chance of becoming the Root Bridge.

## 3. Display the Current Root Bridge

Display STP information:

```
enable
show spanning-tree
```

Display Root Bridge information:

```
show spanning-tree root
```

Display the Root Bridge for a specific VLAN:

```
show spanning-tree vlan 20
```

Example output:

```
Root ID    Priority    24596
           Address     001b.0c12.3456
           This bridge is the root
```

If you see `This bridge is the root`, the local switch is the Root Bridge for that VLAN.

## 4. Configure a Switch as Root Bridge

Cisco IOS provides the `root primary` macro to make a switch the preferred Root Bridge.

Example: Configure SW1 as the Root Bridge for VLAN 20.

```
configure terminal
spanning-tree vlan 20 root primary
end
```

Verify:

```
show spanning-tree vlan 20
```

The switch should identify itself as the Root Bridge.

## 5. Configure Root Bridge for Multiple VLANs

In a network using multiple VLANs, you can configure one switch as the Root Bridge for several VLANs.

Your lab VLANs:

- VLAN 10 - MANAGEMENT
    
- VLAN 20 - ADMIN
    
- VLAN 30 - IT
    
- VLAN 40 - SERVERS
    
- VLAN 50 - GUEST
    
- VLAN 60 - PRINTERS
    
- VLAN 99 - NET-MGMT
    

Configure SW1 as Root Bridge for these VLANs:

```
configure terminal
spanning-tree vlan 10,20,30,40,50,60,99 root primary
end
```

Verify:

```
show spanning-tree root
```

You can also verify each VLAN individually:

```
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 50
show spanning-tree vlan 60
show spanning-tree vlan 99
```

## 6. Configure a Secondary Root Bridge

A secondary Root Bridge provides a backup candidate if the primary Root Bridge becomes unavailable.

On SW2, configure:

```
configure terminal
spanning-tree vlan 10,20,30,40,50,60,99 root secondary
end
```

Verify:

```
show spanning-tree root
```

The secondary configuration normally assigns a priority lower than the default, but higher than the primary Root Bridge's priority.

**Important:** The secondary Root Bridge is not active as Root Bridge while the primary remains elected. It becomes Root Bridge only if it wins a subsequent election.

## 7. Configure Bridge Priority Manually

You can configure the bridge priority directly instead of using the root macros.

Example: Set SW1 priority to 24576 for VLAN 20.

```
configure terminal
spanning-tree vlan 20 priority 24576
end
```

Common priority values:

|Priority|Preference|
|---|---|
|0|Highest|
|4096|Very high|
|8192|High|
|16384|High|
|24576|Higher than default|
|32768|Default|
|36864|Lower than default|
|61440|Lowest|

Priority values must be multiples of 4096.

Verify:

```
show spanning-tree vlan 20
```

**Note:** With extended system ID, the displayed Bridge ID priority includes the VLAN ID. For example, a configured priority of 24576 for VLAN 20 may appear as 24596.

## 8. Understand Root Ports and Designated Ports

After the Root Bridge is elected, STP determines port roles.

|Port Role|Description|
|---|---|
|Root Port|Best path from a non-root switch toward the Root Bridge|
|Designated Port|Forwarding port selected for a network segment|
|Alternate Port|Backup path toward the Root Bridge|
|Disabled Port|Not participating in STP|

The Root Bridge has designated ports for its active STP segments. It does not have a Root Port.

Display port roles:

```
show spanning-tree vlan 20
```

Example:

```
Interface   Role  Sts  Cost
Gi0/1       Desg  FWD  4
Gi0/2       Desg  FWD  4
```

On a non-root switch, a port toward the Root Bridge will normally be identified as `Root`.

## 9. Verify Root Bridge Election

Useful commands:

Display the Root Bridge:

```
show spanning-tree root
```

Display STP for VLAN 20:

```
show spanning-tree vlan 20
```

Display STP for all VLANs:

```
show spanning-tree
```

Display STP summary:

```
show spanning-tree summary
```

Display interface details:

```
show spanning-tree interface gigabitEthernet 0/1 detail
```

Check switch logs:

```
show logging
```

## 10. Practical Lab Topology

Example topology with three switches:

```
              SW1
          (Root Bridge)
             /    \
            /      \
          SW2------SW3
```

SW1 is the primary Root Bridge.

SW2 is the secondary Root Bridge.

SW3 is a normal Layer 2 switch.

### Exercise 1 - Configure the Primary Root Bridge

On SW1:

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,50,60,99 root primary
end
```

### Exercise 2 - Configure the Secondary Root Bridge

On SW2:

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,50,60,99 root secondary
end
```

### Exercise 3 - Configure SW3

On SW3:

```
configure terminal
spanning-tree mode rapid-pvst
end
```

Ensure all switches use compatible STP configurations.

### Exercise 4 - Verify the Primary Root Bridge

On SW1:

```
show spanning-tree root
```

On SW2 and SW3:

```
show spanning-tree vlan 20
```

Confirm that SW1 is identified as the Root Bridge.

### Exercise 5 - Test Root Bridge Failover

In a controlled lab:

1. Verify that SW1 is the current Root Bridge.
    
2. Disconnect or shut down SW1's redundant inter-switch links, or power down SW1.
    
3. Allow STP to reconverge.
    
4. Check whether SW2 becomes the Root Bridge.
    

Verify:

```
show spanning-tree root
```

Restore SW1 and observe the election again.

**Warning:** Perform this test only in a lab or maintenance window. Do not disconnect production infrastructure.

## 11. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Wrong switch becomes Root Bridge|Another switch has a lower Bridge ID|Check bridge priorities and MAC addresses|
|Root Bridge differs between VLANs|Different priorities per VLAN|Verify each VLAN independently|
|Secondary switch does not become root|Another switch has a better Bridge ID|Check all participating switches|
|Unexpected topology changes|Link instability or switch reconnection|Inspect logs and physical links|
|STP topology does not converge as expected|Incompatible STP configuration or connectivity issue|Check STP mode and trunk links|

Useful commands:

```
show spanning-tree
show spanning-tree root
show spanning-tree vlan 20
show spanning-tree summary
show interfaces trunk
show logging
```

## 12. Best Practices

- Explicitly choose the primary Root Bridge.
    
- Configure a secondary Root Bridge.
    
- Avoid relying entirely on automatic Root Bridge election.
    
- Use consistent STP modes across the network.
    
- Plan Root Bridge placement according to network topology and traffic paths.
    
- Verify Root Bridge election for every VLAN.
    
- Monitor STP topology changes.
    
- Avoid changing bridge priorities without understanding the network impact.
    
- Never disable STP on a network with redundant Layer 2 links.
    

## 13. Command Reference

|Command|Purpose|
|---|---|
|`show spanning-tree`|Display STP information|
|`show spanning-tree root`|Display Root Bridge information|
|`show spanning-tree vlan 20`|Display STP for VLAN 20|
|`spanning-tree vlan 20 root primary`|Configure preferred Root Bridge|
|`spanning-tree vlan 20 root secondary`|Configure secondary Root Bridge|
|`spanning-tree vlan 20 priority 24576`|Set bridge priority|
|`spanning-tree mode rapid-pvst`|Enable Rapid PVST+|
|`show spanning-tree summary`|Display STP summary|
|`copy running-config startup-config`|Save configuration|

## 14. Related Notes

- [[Configure Spanning Tree Protocol]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Create and Name VLANs]]
    
- [[Verify VLAN Configuration]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
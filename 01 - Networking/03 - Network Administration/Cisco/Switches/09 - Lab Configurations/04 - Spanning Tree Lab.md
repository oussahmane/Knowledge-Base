# Spanning Tree Lab

## 1. Lab Overview

### Objective

Understand and configure Spanning Tree Protocol (STP) on Cisco switches.

In this lab, you will:

- Understand why Layer 2 switching loops occur.
    
- Observe STP root bridge election.
    
- Identify root, designated and alternate ports.
    
- Configure bridge priorities.
    
- Configure Rapid PVST+.
    
- Test redundant links.
    
- Configure PortFast and BPDU Guard on edge ports.
    
- Verify STP convergence and troubleshoot problems.
    

### Hardware

|Component|Description|
|---|---|
|Switch 1|Cisco Catalyst WS-C2960+48PST-L|
|Switch 2|Cisco Catalyst or compatible STP switch|
|Switch 3|Cisco Catalyst or compatible STP switch|
|End devices|PCs or laptops|
|Connections|Ethernet cables|
|Management|Console access|

**Important:** A complete redundancy lab requires at least two switches with multiple physical connections. Three switches are recommended for observing root bridge election and alternate paths.

## 2. Understanding the Problem: Switching Loops

A Layer 2 switching loop occurs when redundant connections create a path that allows Ethernet frames to circulate repeatedly.

Possible consequences include:

- Broadcast storms.
    
- Duplicate frames.
    
- MAC address table instability.
    
- Network congestion.
    
- Network outages.
    

STP prevents these loops by logically blocking redundant paths while keeping them available as backups.

When a forwarding path fails, STP can activate an alternate path.

## 3. Lab Topology

Use three switches connected in a triangle.

```
                  SW1
                 /   \
                /     \
               /       \
             SW2-------SW3
```

Physical connections:

|Connection|Interface A|Interface B|
|---|---|---|
|SW1 - SW2|Gi0/1|Gi0/1|
|SW1 - SW3|Gi0/2|Gi0/1|
|SW2 - SW3|Gi0/2|Gi0/2|

The interface numbers are examples. Verify the actual interfaces available on each switch before connecting them.

### IP Management Plan

|Device|Management IP|Subnet|
|---|---|---|
|SW1|192.168.99.11|/24|
|SW2|192.168.99.12|/24|
|SW3|192.168.99.13|/24|

These addresses are optional examples for managing the switches. Management VLAN 99 must exist and have an active path.

## 4. Step 1 - Prepare the Switches

Connect to each switch through its console.

Check the device information:

```
Switch# show version
Switch# show interfaces status
Switch# show vlan brief
```

Configure hostnames.

### SW1

```
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# end
```

### SW2

```
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# end
```

### SW3

```
Switch# configure terminal
Switch(config)# hostname SW3
SW3(config)# end
```

## 5. Step 2 - Configure the VLAN

Create VLAN 99 for management on each switch:

```
configure terminal

vlan 99
 name NET-MGMT
 exit

end
```

If using management IP addresses, configure the SVI on each switch.

Example for SW1:

```
configure terminal

interface vlan 99
 ip address 192.168.99.11 255.255.255.0
 no shutdown
 exit

end
```

Use `192.168.99.12` on SW2 and `192.168.99.13` on SW3.

Ensure VLAN 99 has an active member port or trunk in a forwarding state.

## 6. Step 3 - Configure the Switch-to-Switch Trunks

For this lab, use VLAN 99 as the native VLAN and carry VLANs 20, 30, 40 and 99.

Create the required VLANs on all switches before configuring trunks.

Example for SW1:

```
SW1# configure terminal

SW1(config)# interface range gigabitEthernet 0/1 - 2
SW1(config-if-range)# description STP_INTER_SWITCH_LINKS
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# switchport trunk native vlan 99
SW1(config-if-range)# switchport trunk allowed vlan 20,30,40,99
SW1(config-if-range)# no shutdown
SW1(config-if-range)# end
```

Configure the corresponding physical trunk ports on SW2 and SW3.

Verify:

```
SW1# show interfaces trunk
SW2# show interfaces trunk
SW3# show interfaces trunk
```

Both ends of each trunk must agree on native VLAN and allowed VLANs.

## 7. Step 4 - Examine the Default STP Configuration

Before changing STP, inspect the current state on every switch:

```
show spanning-tree
```

Check a particular VLAN:

```
show spanning-tree vlan 99
```

Display the root bridge:

```
show spanning-tree root
```

Display the STP summary:

```
show spanning-tree summary
```

Observe:

- Root bridge ID.
    
- Local bridge ID.
    
- Root port.
    
- Designated ports.
    
- Alternate ports.
    
- Port states.
    
- Path costs.
    

The switch with the lowest Bridge ID becomes the root bridge.

The Bridge ID consists of bridge priority, extended system ID and MAC address.

## 8. Step 5 - Configure Rapid PVST+

Rapid PVST+ provides a separate spanning-tree instance for each VLAN and generally converges faster than traditional 802.1D STP.

Configure it on all three switches:

```
configure terminal
spanning-tree mode rapid-pvst
end
```

Verify:

```
show spanning-tree summary
```

Confirm that all participating switches use a compatible STP mode.

## 9. Step 6 - Elect SW1 as the Root Bridge

The root bridge is the logical reference point for STP topology calculations.

Set SW1 as the preferred root bridge for VLANs 20, 30, 40 and 99:

```
SW1# configure terminal

SW1(config)# spanning-tree vlan 20,30,40,99 priority 4096

SW1(config)# end
```

Set SW2 as the backup root bridge:

```
SW2# configure terminal

SW2(config)# spanning-tree vlan 20,30,40,99 priority 8192

SW2(config)# end
```

SW3 retains its default priority unless you configure otherwise.

Lower bridge priority values are preferred during root bridge election.

Verify on every switch:

```
show spanning-tree root
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 99
```

Expected result:

- SW1 is root for the configured VLANs.
    
- SW2 is configured as the preferred backup.
    
- SW3 participates in STP calculations.
    

**Note:** The actual port roles depend on link costs, port IDs and topology. Do not assume a particular physical link will be blocked without examining the output.

## 10. Step 7 - Understand STP Port Roles

STP assigns roles to switch ports.

|Port role|Purpose|
|---|---|
|Root Port|Best path toward the root bridge|
|Designated Port|Forwarding port for a network segment|
|Alternate Port|Backup path toward the root bridge|
|Backup Port|Backup port on a shared segment|

On a typical redundant three-switch topology:

- SW1 has designated ports on its connected segments.
    
- SW2 and SW3 each select a root port toward SW1.
    
- One redundant path may become an alternate port.
    

Verify:

```
show spanning-tree vlan 99
```

## 11. Step 8 - Understand STP Port States

Traditional STP uses these port states:

|State|Description|
|---|---|
|Blocking|Does not forward normal user traffic|
|Listening|Participates in STP calculations|
|Learning|Learns MAC addresses|
|Forwarding|Forwards frames|
|Disabled|Not participating|

Rapid PVST+ uses these states:

|State|Description|
|---|---|
|Discarding|Does not forward normal traffic|
|Learning|Learns MAC addresses|
|Forwarding|Forwards frames|

An alternate port normally remains in a discarding state until it becomes necessary.

## 12. Step 9 - Test Redundant Links

First, verify the topology:

```
SW1# show spanning-tree vlan 99
SW2# show spanning-tree vlan 99
SW3# show spanning-tree vlan 99
```

Identify an alternate port.

If you intentionally disconnect or disable an active forwarding link, STP should recalculate the topology and may activate the alternate path.

Example administrative shutdown of a verified redundant interface:

```
SW1# configure terminal
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# shutdown
SW1(config-if)# end
```

Observe the changes:

```
SW2# show spanning-tree vlan 99
SW3# show spanning-tree vlan 99
```

Restore the interface:

```
SW1# configure terminal
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no shutdown
SW1(config-if)# end
```

Check the topology again.

**Important:** Perform this test only in your isolated lab. Do not disable an interface carrying your only management path.

## 13. Step 10 - Configure PortFast

PortFast is designed for access ports connected to end devices.

It allows an edge port to transition quickly to forwarding.

Example on a PC access port:

```
SW1# configure terminal

SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# spanning-tree portfast
SW1(config-if)# end
```

Verify:

```
SW1# show spanning-tree interface fastEthernet 0/1 detail
```

Do not enable PortFast on ordinary inter-switch links.

## 14. Step 11 - Configure BPDU Guard

BPDU Guard protects PortFast edge ports from unexpected BPDUs.

If a BPDU is received on a BPDU Guard-protected interface, the interface is placed into an error-disabled state.

Configure it on a specific access port:

```
SW1# configure terminal

SW1(config)# interface fastEthernet 0/1
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# end
```

Alternatively, enable it globally for PortFast-enabled ports:

```
SW1# configure terminal
SW1(config)# spanning-tree portfast bpduguard default
SW1(config)# end
```

Verify:

```
SW1# show spanning-tree summary
SW1# show errdisable recovery
```

Only apply this protection to appropriate edge ports.

## 15. Step 12 - Verify the Final STP Configuration

Run these commands on each switch.

### STP Summary

```
show spanning-tree summary
```

### Root Bridge

```
show spanning-tree root
```

### VLAN 99

```
show spanning-tree vlan 99
```

### Interface Details

```
show spanning-tree interface gigabitEthernet 0/1 detail
```

### Trunk Status

```
show interfaces trunk
```

### Interface Status

```
show interfaces status
```

Record the root bridge and port roles for each VLAN.

## 16. Troubleshooting

### Unexpected Root Bridge

Check:

```
show spanning-tree vlan 99
```

Compare the bridge priorities and MAC addresses.

The lowest Bridge ID wins the election.

### All Redundant Links Appear to Forward

Check:

```
show spanning-tree vlan 99
```

Verify that the links actually form a Layer 2 loop for that VLAN and that STP is enabled and operating consistently.

### Port Is Blocking or Discarding

This is not necessarily an error.

STP may intentionally block redundant paths to prevent loops.

Inspect the root bridge, port role and path cost before making changes.

### Port Is Err-Disabled

Check:

```
show interfaces status
show logging
show errdisable recovery
```

If BPDU Guard caused the condition, investigate why BPDUs arrived on the edge port before restoring it.

### Native VLAN Mismatch

Check:

```
show interfaces trunk
```

Ensure both ends use the same native VLAN.

## 17. Save the Configuration

Once the lab is verified:

```
Switch# copy running-config startup-config
```

Repeat on all three switches.

## 18. Expected Results

|Test|Expected result|
|---|---|
|Rapid PVST+|Enabled on all participating switches|
|Root bridge|SW1 for VLANs 20, 30, 40 and 99|
|Backup root|SW2 has preferred backup priority|
|Redundant path|At least one alternate path where the topology requires it|
|Link failure|STP recalculates the topology|
|PortFast|Enabled on selected edge ports|
|BPDU Guard|Protects selected edge ports|
|VLAN connectivity|Works over forwarding paths|

## 19. Lab Completion Checklist

- Connect three switches in a redundant topology.
    
- Configure the required VLANs.
    
- Configure trunk links.
    
- Verify default STP operation.
    
- Configure Rapid PVST+ on all switches.
    
- Elect SW1 as root bridge.
    
- Configure SW2 as backup root.
    
- Identify root and designated ports.
    
- Identify alternate ports.
    
- Test a redundant link failure.
    
- Restore the link.
    
- Configure PortFast on an edge port.
    
- Configure BPDU Guard.
    
- Verify STP operation.
    
- Save the configurations.
    

## 20. Key Concepts

|Concept|Meaning|
|---|---|
|STP|Prevents Layer 2 switching loops|
|Root Bridge|Reference bridge for STP calculations|
|Bridge ID|Priority and MAC-based bridge identifier|
|Root Port|Best path toward the root bridge|
|Designated Port|Forwarding port for a segment|
|Alternate Port|Backup path toward the root bridge|
|Rapid PVST+|Rapid spanning tree per VLAN|
|PortFast|Fast transition for edge ports|
|BPDU Guard|Protects edge ports against unexpected BPDUs|
|Convergence|Recalculation after topology changes|

## Related Notes

- [[Configure Spanning Tree Protocol]]
    
- [[Configure Root Bridge]]
    
- [[PortFast and BPDU Guard]]
    
- [[Troubleshoot Spanning Tree]]
    
- [[VLAN Segmentation Lab]]
    
- [[Inter-VLAN Routing Lab]]
    
- [[Configure Trunk Ports]]
    
- [[My Catalyst 2960+ Switch Configuration]]
    
- [[Show Commands Reference]]
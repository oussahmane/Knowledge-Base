# Troubleshoot Spanning Tree

## 1. Overview

Spanning Tree Protocol (STP) prevents Layer 2 switching loops in Ethernet networks by creating a loop-free logical topology.

STP problems can cause:

- Unexpected blocked ports.
    
- Loss of network connectivity.
    
- Incorrect root bridge selection.
    
- Slow network convergence.
    
- Broadcast storms.
    
- Intermittent connectivity.
    
- Unexpected topology changes.
    

The objective of STP troubleshooting is to identify why a port is forwarding, blocking, or changing states and determine whether that behavior is expected.

## 2. Understand the STP Topology

Example topology with three switches:

```
              +---------+
              |   SW1   |
              |  ROOT   |
              +---------+
                /     \
               /       \
          Gi0/1         Gi0/2
             /           \
        +---------+   +---------+
        |   SW2   |---|   SW3   |
        +---------+   +---------+
```

Because redundant paths exist, STP selects a loop-free topology.

One switch becomes the Root Bridge. Other switches select their Root Ports, and redundant paths may become Alternate or Blocking ports.

## 3. Step 1: Check STP Status

Start by checking whether spanning tree is enabled.

```
show spanning-tree
```

This command displays:

- Root Bridge information.
    
- Local Bridge ID.
    
- Bridge priority.
    
- Root port.
    
- Port roles.
    
- Port states.
    
- STP timers.
    

Check a specific VLAN:

```
show spanning-tree vlan 20
```

Check the STP summary:

```
show spanning-tree summary
```

For your network, inspect important VLANs individually:

```
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 99
```

## 4. Step 2: Identify the Root Bridge

The Root Bridge is the central reference point for STP path calculations.

Check:

```
show spanning-tree root
```

Or inspect a specific VLAN:

```
show spanning-tree vlan 20
```

Look for:

- Root ID.
    
- Root Bridge MAC address.
    
- Root Bridge priority.
    
- Local Bridge ID.
    
- Root Port.
    

### Understanding Root Bridge selection

The switch with the lowest Bridge ID becomes the Root Bridge.

Bridge ID consists of:

- Bridge priority.
    
- Extended system ID (VLAN information).
    
- Switch MAC address.
    

If priorities are equal, the lowest MAC address wins.

### Common problem: Wrong Root Bridge

A switch that should not be the root may become the root because it has a lower Bridge ID.

To configure the intended root switch:

```
configure terminal
spanning-tree vlan 20 root primary
end
```

For a secondary root:

```
configure terminal
spanning-tree vlan 20 root secondary
end
```

Verify:

```
show spanning-tree vlan 20
```

## 5. Step 3: Check Port Roles and States

Check:

```
show spanning-tree
```

Common port roles:

|Role|Description|
|---|---|
|Root|Best path toward the Root Bridge|
|Designated|Forwards traffic for its network segment|
|Alternate|Backup path toward the Root Bridge|
|Backup|Backup for another port on the same shared segment|

Common port states:

|State|Description|
|---|---|
|Forwarding|Forwards normal traffic|
|Blocking|Does not forward user traffic|
|Listening|Participates in STP convergence|
|Learning|Learns MAC addresses but does not forward user traffic|
|Disabled|Not participating in STP|

**Important:** A blocked or alternate port is not necessarily a problem. It may be required to prevent a switching loop.

## 6. Step 4: Investigate a Blocked Port

A redundant link may be placed into a blocking or alternate state by STP.

Inspect the interface:

```
show spanning-tree interface gigabitEthernet 0/1
```

Display detailed information:

```
show spanning-tree interface gigabitEthernet 0/1 detail
```

Check:

- Port role.
    
- Port state.
    
- Path cost.
    
- Port priority.
    
- Received and transmitted BPDUs.
    
- Topology changes.
    

If a port is blocking, investigate:

1. Which switch is the Root Bridge?
    
2. Which port is the Root Port?
    
3. Which path has the lowest STP cost?
    
4. Is the redundant link expected?
    
5. Is the topology correctly designed?
    

Do not manually disable STP to force a blocked port into forwarding.

## 7. Step 5: Check STP Path Cost

STP uses path cost to determine the best route toward the Root Bridge.

Lower path cost is preferred.

Check:

```
show spanning-tree vlan 20
```

Example interface configuration:

```
configure terminal

interface gigabitEthernet 0/1
spanning-tree vlan 20 cost 10
end
```

This changes the STP path cost for VLAN 20 on that interface.

To restore automatic cost calculation:

```
configure terminal

interface gigabitEthernet 0/1
no spanning-tree vlan 20 cost
end
```

Use manual path costs only when the topology requires a specific path preference.

## 8. Step 6: Check STP Priority

Bridge priority influences Root Bridge election.

Check:

```
show spanning-tree vlan 20
```

Configure a priority:

```
configure terminal
spanning-tree vlan 20 priority 4096
end
```

STP bridge priorities use increments of 4096.

Common values:

|Priority|Purpose|
|---|---|
|0|Highest root election preference|
|4096|High root election preference|
|8192|High root election preference|
|32768|Default bridge priority|

To restore the default:

```
configure terminal
spanning-tree vlan 20 priority 32768
end
```

Lower priority values are preferred.

## 9. Step 7: Investigate Layer 2 Loops

A Layer 2 loop can cause a broadcast storm.

Symptoms include:

- High network traffic.
    
- Slow network performance.
    
- High CPU utilization.
    
- Frequent STP topology changes.
    
- MAC address flapping.
    
- Intermittent connectivity.
    

Useful commands:

```
show spanning-tree
show spanning-tree detail
show interfaces status
show mac address-table
show logging
```

### What is MAC address flapping?

MAC address flapping occurs when the same MAC address is repeatedly learned on different switch ports.

This can indicate:

- A Layer 2 loop.
    
- Incorrect cabling.
    
- An unexpected network connection.
    
- A device connected through multiple paths.
    

Check system logs:

```
show logging
```

Investigate the affected interfaces and physical topology before making changes.

## 10. Step 8: Check Topology Changes

STP topology changes can trigger MAC address table updates and temporary traffic disruption.

Display detailed STP information:

```
show spanning-tree detail
```

Inspect a particular VLAN:

```
show spanning-tree vlan 20 detail
```

Look for:

- Number of topology changes.
    
- Time since the last topology change.
    
- Interface responsible for the last change.
    
- Topology change notifications.
    

Frequent topology changes may indicate:

- Unstable physical links.
    
- Devices being connected or disconnected.
    
- Incorrect PortFast configuration.
    
- Switching loops.
    
- Faulty interfaces or cables.
    

## 11. Step 9: Check PortFast and BPDU Guard

PortFast allows an appropriate edge port to transition directly to forwarding.

BPDU Guard protects edge ports by placing them into err-disabled state if a BPDU is received.

Check interface configuration:

```
show running-config interface fastEthernet 0/1
```

Check STP details:

```
show spanning-tree interface fastEthernet 0/1 detail
```

Check interface status:

```
show interfaces status
```

Example configuration for an end-device port:

```
configure terminal

interface fastEthernet 0/1
spanning-tree portfast
spanning-tree bpduguard enable
end
```

**Important:**

- Use PortFast only on ports connected to end devices.
    
- Do not use it on ordinary switch-to-switch links.
    
- BPDU Guard can disable a port when it receives a BPDU.
    

If a port becomes err-disabled, investigate why it received a BPDU before recovering it.

## 12. Step 10: Check STP Mode

Cisco switches support several spanning tree modes.

Check the current mode:

```
show spanning-tree summary
```

Common modes:

|Mode|Description|
|---|---|
|PVST+|Separate spanning tree instance per VLAN|
|Rapid PVST+|Rapid convergence per VLAN|
|MST|Maps VLANs to multiple spanning tree instances|

To configure Rapid PVST+:

```
configure terminal
spanning-tree mode rapid-pvst
end
```

Verify:

```
show spanning-tree summary
```

**Important:** Use compatible STP modes across the network and plan a coordinated change before modifying a production topology.

## 13. Step 11: Check Physical Interfaces

STP problems may be caused by physical connectivity problems.

Check:

```
show interfaces status
show interfaces gigabitEthernet 0/1
show interfaces description
```

Inspect:

- Interface status.
    
- Input errors.
    
- CRC errors.
    
- Link resets.
    
- Speed and duplex.
    
- Interface descriptions.
    

A faulty cable or unstable link can cause repeated STP topology changes.

## 14. Common STP Problems and Solutions

|Problem|Possible cause|Useful command|
|---|---|---|
|Wrong Root Bridge|Incorrect bridge priority|`show spanning-tree root`|
|Port is blocking|STP selected a redundant path|`show spanning-tree`|
|Frequent topology changes|Unstable link or edge-port activity|`show spanning-tree detail`|
|Network broadcast storm|Layer 2 loop|`show logging`|
|Port enters err-disabled state|BPDU Guard violation|`show interfaces status`|
|Unexpected forwarding path|Incorrect STP cost or priority|`show spanning-tree vlan 20`|
|STP not operating as expected|Different STP modes or configuration|`show spanning-tree summary`|
|Intermittent connectivity|Physical link instability|`show interfaces`|

## 15. Complete STP Troubleshooting Workflow

Follow this sequence when diagnosing spanning tree problems:

1. Check whether STP is enabled.
    
2. Identify the Root Bridge.
    
3. Inspect port roles and states.
    
4. Identify blocked or alternate ports.
    
5. Verify STP priority and path cost.
    
6. Investigate topology changes.
    
7. Check for Layer 2 loops and MAC flapping.
    
8. Verify PortFast and BPDU Guard configuration.
    
9. Check STP mode.
    
10. Inspect physical interfaces and cables.
    
11. Correct the underlying problem.
    
12. Verify the resulting topology.
    

### Essential commands

```
show spanning-tree
show spanning-tree summary
show spanning-tree root
show spanning-tree vlan 20
show spanning-tree detail
show spanning-tree interface gigabitEthernet 0/1 detail
show interfaces status
show interfaces
show mac address-table
show logging
```

## 16. Lab Exercise

### Objective

Troubleshoot STP on a network with three switches and redundant links.

### Topology

```
                +---------+
                |   SW1   |
                |   ROOT  |
                +---------+
                  /     \
                 /       \
                /         \
          +---------+---+---------+
          |   SW2   |   |   SW3   |
          +---------+   +---------+
```

### Tasks

1. Connect the three switches using redundant links.
    
2. Create VLAN 20 on all switches.
    
3. Configure trunk links between switches.
    
4. Enable Rapid PVST+ consistently.
    
5. Configure SW1 as the intended Root Bridge.
    
6. Inspect the Root Port and Designated Ports.
    
7. Identify the alternate or blocking port.
    
8. Disconnect one active link and observe reconvergence.
    
9. Reconnect the link and inspect the resulting topology.
    

### Commands to use

```
show spanning-tree
show spanning-tree vlan 20
show spanning-tree root
show spanning-tree summary
show spanning-tree detail
```

### Expected result

- SW1 is the Root Bridge.
    
- SW2 and SW3 select their best Root Ports.
    
- Redundant paths are prevented from forwarding in a way that creates a loop.
    
- Connectivity is maintained through the remaining valid path when a link fails.
    

## 17. Best Practices

- Designate the intended Root Bridge.
    
- Configure a secondary Root Bridge.
    
- Keep STP enabled.
    
- Use Rapid PVST+ when appropriate and consistently configured.
    
- Enable PortFast only on edge ports.
    
- Use BPDU Guard on appropriate edge ports.
    
- Investigate frequent topology changes.
    
- Monitor MAC address flapping.
    
- Never force blocked ports into forwarding without understanding the topology.
    
- Document switch connections and STP roles.
    

## Related Notes

- [[Configure Spanning Tree Protocol]]
    
- [[Configure Root Bridge]]
    
- [[PortFast and BPDU Guard]]
    
- [[Configure Trunk Ports]]
    
- [[Troubleshoot Trunk Ports]]
    
- [[Troubleshoot VLAN Connectivity]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Show Commands Reference]]
    
- [[Interface Status and Statistics]]
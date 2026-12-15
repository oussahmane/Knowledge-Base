# Troubleshoot Trunk Ports

## 1. Overview

A trunk port is a switch interface that carries traffic for multiple VLANs between network devices.

Trunk connectivity problems can prevent devices on different switches from communicating, even when VLANs are correctly configured.

Common causes include:

- Incorrect trunk mode.
    
- Trunk negotiation problems.
    
- VLAN missing from the allowed VLAN list.
    
- Native VLAN mismatch.
    
- VLAN does not exist on one switch.
    
- Physical link problems.
    
- Spanning Tree Protocol blocking the port.
    
- Inconsistent trunk configuration between switches.
    

## 2. Understand the Trunk Topology

Example:

```
       +-------------+               +-------------+
       |    SW1      |               |     SW2     |
       +-------------+               +-------------+
              |                            |
              +------ Gi0/1 --------------+
                     TRUNK
                VLAN 20,30,40
```

Both switches must have compatible trunk configurations.

Example VLAN design:

|VLAN|Name|
|---|---|
|20|ADMIN|
|30|IT|
|40|SERVERS|
|50|GUEST|
|60|PRINTERS|
|99|NET-MGMT|
|999|NATIVE|

## 3. Step 1: Check Physical Interface Status

First, verify that the physical connection is operational.

```
show interfaces status
```

Inspect a specific interface:

```
show interfaces gigabitEthernet 0/1
```

Check for:

- Connected status.
    
- Physical link.
    
- Speed and duplex.
    
- Input and output errors.
    
- Interface resets.
    

Common statuses:

|Status|Meaning|
|---|---|
|connected|Physical link is operational|
|notconnect|No active physical connection|
|disabled|Interface administratively shut down|
|err-disabled|Interface disabled due to an error condition|

If the interface is administratively disabled and should be active:

```
configure terminal
interface gigabitEthernet 0/1
no shutdown
end
```

## 4. Step 2: Check Whether the Port Is Trunking

Use:

```
show interfaces trunk
```

This command displays active trunk interfaces and their VLAN information.

Check:

- Port.
    
- Encapsulation.
    
- Status.
    
- Native VLAN.
    
- Allowed VLANs.
    
- VLANs allowed and active.
    
- VLANs forwarding and not pruned.
    

If Gi0/1 does not appear, it may not be operating as a trunk.

Inspect the switchport configuration:

```
show interfaces gigabitEthernet 0/1 switchport
```

Look for:

- Administrative Mode.
    
- Operational Mode.
    
- Access Mode VLAN.
    
- Trunking Native Mode VLAN.
    
- Trunking VLANs Enabled.
    

## 5. Step 3: Configure Trunk Mode

For a Catalyst 2960, configure the trunk explicitly:

```
configure terminal

interface gigabitEthernet 0/1
switchport mode trunk
end
```

**Important:** The Catalyst 2960 uses 802.1Q trunking. It does not require the command `switchport trunk encapsulation dot1q`.

Configure the corresponding interface on the other switch as well.

Verify:

```
show interfaces trunk
```

## 6. Step 4: Verify Allowed VLANs

A trunk may be operational while some VLANs are not permitted across it.

Check:

```
show interfaces trunk
```

Example: Allow VLANs 20, 30, 40, 50, 60, 99, and 999.

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan 20,30,40,50,60,99,999
end
```

To add a VLAN without replacing the existing list:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan add 10
end
```

To remove a VLAN:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan remove 50
end
```

**Warning:** The command without `add` or `remove` replaces the entire allowed VLAN list.

Verify again:

```
show interfaces trunk
```

## 7. Step 5: Verify VLAN Existence

A VLAN must exist and be active on the relevant switches.

Check:

```
show vlan brief
```

If VLAN 20 is missing:

```
configure terminal

vlan 20
name ADMIN
end
```

Repeat on the other switch if necessary.

Verify:

```
show vlan id 20
```

Remember that a VLAN can be allowed on a trunk but still not be active or forwarding.

## 8. Step 6: Check Native VLAN Mismatch

The native VLAN carries untagged traffic on an 802.1Q trunk.

For your network design, VLAN 999 is the designated native VLAN.

Check:

```
show interfaces trunk
```

Example of a mismatch:

|Switch|Interface|Native VLAN|
|---|---|---|
|SW1|Gi0/1|999|
|SW2|Gi0/1|1|

Both sides should use VLAN 999.

Correct SW1:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk native vlan 999
end
```

Correct SW2:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk native vlan 999
end
```

Verify:

```
show interfaces trunk
```

**Important:** Ensure VLAN 999 exists on both switches and is allowed on the trunk.

## 9. Step 7: Check Spanning Tree Protocol

STP prevents Layer 2 switching loops by placing redundant paths into a non-forwarding state.

Check:

```
show spanning-tree
```

Inspect a particular VLAN:

```
show spanning-tree vlan 20
```

Inspect the trunk interface:

```
show spanning-tree interface gigabitEthernet 0/1 detail
```

Check:

- Root Bridge.
    
- Root Port.
    
- Designated Port.
    
- Port role.
    
- Port state.
    

A trunk may be operational but not forwarding traffic for a particular VLAN because of STP.

Do not disable STP to fix a blocked port. First determine whether the blocking state is expected.

## 10. Step 8: Check Trunk Configuration on Both Switches

Trunk configuration should be compatible at both ends.

Example configuration for SW1:

```
configure terminal

interface gigabitEthernet 0/1
description TRUNK-TO-SW2
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 20,30,40,50,60,99,999
no shutdown
end
```

Example configuration for SW2:

```
configure terminal

interface gigabitEthernet 0/1
description TRUNK-TO-SW1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 20,30,40,50,60,99,999
no shutdown
end
```

Verify both switches:

```
show interfaces trunk
show running-config
```

## 11. Step 9: Check MAC Address Learning

Verify whether devices behind the other switch are being learned.

```
show mac address-table
```

Filter by VLAN:

```
show mac address-table vlan 20
```

Filter by trunk interface:

```
show mac address-table interface gigabitEthernet 0/1
```

If expected MAC addresses are missing:

- Verify the access port VLAN.
    
- Check the trunk allowed VLAN list.
    
- Check STP forwarding state.
    
- Generate traffic between devices.
    
- Check physical connectivity.
    

## 12. Step 10: Check Interface Errors

Inspect detailed interface statistics:

```
show interfaces gigabitEthernet 0/1
```

Look for:

- CRC errors.
    
- Input errors.
    
- Output errors.
    
- Collisions.
    
- Interface resets.
    

Possible causes include:

- Damaged Ethernet cable.
    
- Incorrect speed or duplex configuration.
    
- Faulty network hardware.
    
- Physical layer problems.
    

Check the connected devices and cable before changing interface settings.

## 13. Common Trunk Problems and Solutions

|Problem|Possible cause|Solution|
|---|---|---|
|Trunk does not appear|Port is not operating as a trunk|Configure `switchport mode trunk`|
|Trunk is down|Cable or interface problem|Check interface status|
|VLAN 20 does not cross the trunk|VLAN not allowed|Add VLAN 20 to the allowed list|
|Native VLAN mismatch|Different native VLANs|Configure VLAN 999 on both ends|
|VLAN is missing|VLAN not created on one switch|Create the VLAN|
|VLAN traffic is blocked|STP blocking|Inspect spanning tree|
|MAC address not learned|Traffic not reaching the switch|Check VLAN, trunk, and physical link|
|Intermittent connectivity|Physical errors or inconsistent configuration|Inspect interface counters and both ends|

## 14. Complete Troubleshooting Workflow

Follow this sequence when a trunk connection is not working:

1. Check the physical cable.
    
2. Verify interface status.
    
3. Check operational trunk status.
    
4. Verify trunk mode on both switches.
    
5. Check the allowed VLAN list.
    
6. Confirm VLANs exist on both switches.
    
7. Verify native VLAN consistency.
    
8. Inspect STP state for affected VLANs.
    
9. Check MAC address learning.
    
10. Inspect interface errors.
    
11. Test connectivity again.
    
12. Save the configuration after confirming the fix.
    

### Essential commands

```
show interfaces status
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show vlan brief
show spanning-tree
show spanning-tree vlan 20
show mac address-table
show interfaces gigabitEthernet 0/1
show running-config
```

## 15. Lab Exercise

### Objective

Troubleshoot a trunk connection between two Cisco switches.

### Initial topology

```
PC1                 SW1                 SW2                 PC2
 |                   |                   |                   |
 +--- Fa0/1 ---------+                   +-------- Fa0/1 ----+
                     |                   |
                     +------ Gi0/1 ------+
                            TRUNK
```

### VLAN configuration

|Device|VLAN|IP address|
|---|---|---|
|PC1|20|192.168.20.10/24|
|PC2|20|192.168.20.11/24|

### Tasks

1. Create VLAN 20 on both switches.
    
2. Assign Fa0/1 to VLAN 20 on both switches.
    
3. Configure Gi0/1 as a trunk.
    
4. Set native VLAN 999 on both sides.
    
5. Allow VLAN 20 and VLAN 999 on the trunk.
    
6. Verify the trunk status.
    
7. Ping PC2 from PC1.
    

### Deliberately introduce a problem

On SW1, remove VLAN 20 from the allowed list:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan 999
end
```

Test connectivity again.

### Troubleshooting

Run:

```
show interfaces trunk
```

Identify that VLAN 20 is missing from the allowed list.

Restore it:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan add 20
end
```

Test again:

```
ping 192.168.20.11
```

Expected result: PC1 and PC2 should communicate after the trunk configuration is corrected, assuming their IP settings and access ports are correct.

## 16. Best Practices

- Configure trunk ports explicitly.
    
- Use consistent native VLANs on both ends.
    
- Allow only required VLANs.
    
- Verify VLAN existence on all relevant switches.
    
- Use STP to prevent switching loops.
    
- Monitor interface errors.
    
- Document trunk connections and their purposes.
    
- Save configurations after successful testing.
    

## Related Notes

- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Troubleshoot VLAN Connectivity]]
    
- [[Verify VLAN Configuration]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Show Commands Reference]]
    
- [[Save and Backup Switch Configuration]]
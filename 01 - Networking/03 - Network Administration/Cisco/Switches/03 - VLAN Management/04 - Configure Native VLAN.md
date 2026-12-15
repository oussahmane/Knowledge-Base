# Configure Native VLAN

## 1. Objective

Configure the Native VLAN on a Cisco switch trunk port.

In IEEE 802.1Q trunking, the Native VLAN is the VLAN used for untagged traffic received on a trunk port.

By default, Cisco switches use **VLAN 1** as the Native VLAN.

For this lab, we use **VLAN 999 (NATIVE)** as the dedicated Native VLAN.

## 2. Requirements

Before configuring the Native VLAN:

- Create VLAN 999 on the switch.
    
- Configure the interface as a trunk port.
    
- Identify the interface connected to the neighboring switch.
    
- Configure the same Native VLAN on both ends of the trunk.
    

Create VLAN 999 if it does not already exist:

```
enable
configure terminal
vlan 999
name NATIVE
end
```

Verify:

```
show vlan brief
```

## 3. Configure Native VLAN on a Trunk Port

Select the trunk interface:

```
configure terminal
interface gigabitEthernet 0/1
```

Configure trunk mode:

```
switchport mode trunk
```

Configure VLAN 999 as the Native VLAN:

```
switchport trunk native vlan 999
```

Add a description:

```
description TRUNK_TO_SW2
```

Exit and save:

```
end
copy running-config startup-config
```

## 4. Configure Both Switches

The Native VLAN must match on both ends of a trunk link.

**SW1:**

```
configure terminal
interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 999
end
copy running-config startup-config
```

**SW2:**

```
configure terminal
interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 999
end
copy running-config startup-config
```

If one switch uses VLAN 999 and the other uses VLAN 1, a Native VLAN mismatch can occur.

## 5. Configure Allowed VLANs

You can explicitly define which VLANs are permitted on the trunk:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan 10,20,30,40,50,60,99,999
end
```

**Important:** VLAN 999 must be included in the allowed VLAN list if you want it carried across the trunk.

## 6. Verify Native VLAN Configuration

Display trunk interfaces:

```
show interfaces trunk
```

Example output:

```
Port      Mode     Encapsulation  Status     Native vlan
Gi0/1     on       802.1q         trunking   999
```

Check the switchport configuration:

```
show interfaces gigabitEthernet 0/1 switchport
```

Look for:

```
Administrative Mode: trunk
Operational Mode: trunk
Trunking Native Mode VLAN: 999
```

Verify VLAN 999 exists:

```
show vlan id 999
```

## 7. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Native VLAN mismatch|Different Native VLANs on each switch|Configure the same VLAN on both ends|
|VLAN 999 missing|VLAN not created|Create VLAN 999|
|Trunk not working|Interface is not trunking|Check `switchport mode trunk`|
|Untagged traffic not working|Native VLAN not allowed or configured inconsistently|Check trunk settings on both switches|
|VLAN not passing|VLAN excluded from allowed list|Add VLAN 999 to the allowed list|

Useful commands:

```
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show vlan brief
show logging
```

## 8. Change or Restore the Native VLAN

Change the Native VLAN to VLAN 100:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk native vlan 100
end
```

Restore the default Native VLAN (VLAN 1):

```
configure terminal
interface gigabitEthernet 0/1
no switchport trunk native vlan
end
```

Save the configuration:

```
copy running-config startup-config
```

## 9. Security Best Practices

- Avoid using VLAN 1 as the Native VLAN.
    
- Use a dedicated Native VLAN that is not assigned to ordinary user devices.
    
- Keep the Native VLAN identical on both ends of every
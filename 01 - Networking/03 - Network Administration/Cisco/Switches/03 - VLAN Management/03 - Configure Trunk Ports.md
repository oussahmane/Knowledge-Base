# Configure Trunk Ports

## 1. Objective

Configure Cisco switch ports as **trunk ports** to carry traffic from multiple VLANs between switches or between a switch and another network device.

A trunk link allows multiple VLANs to share a single physical connection using IEEE 802.1Q VLAN tagging.

## 2. Access Port vs Trunk Port

|Feature|Access Port|Trunk Port|
|---|---|---|
|VLANs|One VLAN|Multiple VLANs|
|Traffic|Usually untagged|Tagged with 802.1Q|
|Typical use|PCs, printers, servers|Switch-to-switch links|
|Configuration|`switchport mode access`|`switchport mode trunk`|

## 3. Verify Available Interfaces

Before configuring a trunk, identify the interfaces connected to other switches.

```
enable
show interfaces status
show interfaces trunk
```

Example topology:

```
        SW1
         |
      Gi0/1
         |
      Gi0/1
        SW2
```

In this example, `Gi0/1` is the trunk interface on both switches.

## 4. Configure a Trunk Port

Enter global configuration mode:

```
configure terminal
```

Select the interface:

```
interface gigabitEthernet 0/1
```

Configure it as a trunk:

```
switchport mode trunk
```

Add an interface description:

```
description TRUNK_TO_SW2
```

Exit and save:

```
end
copy running-config startup-config
```

**Important:** On the Catalyst 2960, trunk encapsulation is IEEE 802.1Q by default. You do not need to configure `switchport trunk encapsulation dot1q`.

## 5. Configure Allowed VLANs

By default, a trunk allows all VLANs that exist and are active on the switch.

To restrict the trunk to specific VLANs:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan 10,20,30,40,50,60,99
end
```

To add another VLAN without replacing the existing allowed list:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan add 100
end
```

To remove a VLAN from the allowed list:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan remove 50
end
```

To allow all VLANs again:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan all
end
```

**Important:** The VLANs must also exist on the neighboring switch. Allowing a VLAN on a trunk does not automatically create that VLAN.

## 6. Configure the Native VLAN

The native VLAN carries untagged traffic across an 802.1Q trunk.

To configure VLAN 999 as the native VLAN:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk native vlan 999
end
```

Configure the same native VLAN on both ends of the trunk.

**Security note:** Use a dedicated, otherwise-unused native VLAN where appropriate. Do not use the native VLAN for ordinary user devices.

## 7. Configure Both Switches

For a trunk between SW1 and SW2, configure both connected interfaces.

**SW1:**

```
enable
configure terminal

interface gigabitEthernet 0/1
description TRUNK_TO_SW2
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999

end
copy running-config startup-config
```

**SW2:**

```
enable
configure terminal

interface gigabitEthernet 0/1
description TRUNK_TO_SW1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999

end
copy running-config startup-config
```

Make sure the VLANs exist on both switches.

## 8. Verify Trunk Configuration

Display active trunk ports:

```
show interfaces trunk
```

Display trunk details for a specific interface:

```
show interfaces gigabitEthernet 0/1 switchport
```

Display VLANs:

```
show vlan brief
```

Display interface status:

```
show interfaces status
```

Check the running configuration:

```
show running-config interface gigabitEthernet 0/1
```

Expected information in `show interfaces trunk` includes:

- Port: trunk interface, such as Gi0/1.
    
- Mode: on.
    
- Encapsulation: 802.1q.
    
- Status: trunking.
    
- Native VLAN: 999.
    
- Allowed VLANs: configured VLAN list.
    

## 9. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Trunk does not appear|Interface is down|Check cable and interface status|
|VLAN traffic does not pass|VLAN not allowed|Check allowed VLAN list|
|VLAN missing|VLAN not created|Create it on both switches|
|Native VLAN mismatch|Different native VLANs|Configure the same native VLAN on both ends|
|Trunk not established|Incorrect port configuration|Verify `switchport mode trunk`|
|One side works incorrectly|Configuration mismatch|Compare both switch configurations|

Useful troubleshooting commands:

```
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show interfaces status
show vlan brief
show running-config
```

## 10. Remove Trunk Configuration

To return an interface to access mode:

```
configure terminal
interface gigabitEthernet 0/1
switchport mode access
switchport access vlan 1
no switchport trunk allowed vlan
no switchport trunk native vlan
end
```

This restores the default allowed VLAN and native VLAN settings, while explicitly setting the interface to access mode.

## 11. Command Reference

|Command|Purpose|
|---|---|
|`switchport mode trunk`|Configure trunk mode|
|`switchport trunk allowed vlan 10,20`|Allow selected VLANs|
|`switchport trunk allowed vlan add 30`|Add a VLAN to allowed list|
|`switchport trunk allowed vlan remove 30`|Remove a VLAN|
|`switchport trunk allowed vlan all`|Allow all VLANs|
|`switchport trunk native vlan 999`|Configure native VLAN|
|`show interfaces trunk`|Display active trunks|
|`show interfaces gi0/1 switchport`|Display switchport details|

## 12. Related Notes

- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Save and Backup Switch Configuration]]
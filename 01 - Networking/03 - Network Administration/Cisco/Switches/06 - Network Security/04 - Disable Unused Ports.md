# Disable Unused Ports

## 1. Overview

Disabling unused switch ports is an important network security practice.

Unused ports can allow unauthorized devices to connect to the network. Administrators should identify unused interfaces, document them, and administratively shut them down.

**Benefits:**

- Prevent unauthorized network access.
    
- Reduce the risk of rogue devices connecting.
    
- Improve network security.
    
- Make port management easier.
    
- Clearly identify unused interfaces.
    

The Cisco command used to disable an interface is:

```
shutdown
```

## 2. Identify Unused Ports

Before disabling ports, inspect the switch interfaces.

### Display interface status

```
show interfaces status
```

This command displays:

- Port number.
    
- Port name.
    
- Status.
    
- VLAN assignment.
    
- Duplex.
    
- Speed.
    
- Media type.
    

Example:

```
Port      Name       Status       Vlan
Fa0/1                connected    20
Fa0/2                connected    20
Fa0/3                notconnect   20
Fa0/4                notconnect   20
Fa0/5                connected    30
Fa0/6                notconnect   30
```

**Important:** A `notconnect` status does not necessarily mean that a port is unused. Verify the connected devices and network documentation before disabling it.

## 3. Disable a Single Unused Port

Example: Disable FastEthernet0/3.

```
enable
configure terminal

interface fastEthernet 0/3
description UNUSED-PORT
shutdown
exit
```

The `shutdown` command administratively disables the interface.

## 4. Disable Multiple Unused Ports

You can configure several interfaces using `interface range`.

Example: Disable Fa0/37 through Fa0/48.

```
configure terminal

interface range fastEthernet 0/37 - 48
description UNUSED-PORT
shutdown
exit

end
```

To disable GigabitEthernet0/1 through GigabitEthernet0/4:

```
configure terminal

interface range gigabitEthernet 0/1 - 4
description UNUSED-PORT
shutdown
exit

end
```

> Check your switch model and interface assignments before applying a range. Never include active uplinks, trunk ports, or connected devices.

## 5. Assign Unused Ports to a Dedicated VLAN

Another security measure is placing unused ports in a dedicated VLAN.

For example, create VLAN 998:

```
configure terminal

vlan 998
name UNUSED_PORTS
exit
```

Assign unused ports to VLAN 998:

```
interface range fastEthernet 0/37 - 48
switchport mode access
switchport access vlan 998
description UNUSED-PORT
shutdown
exit

end
```

**Why use a dedicated VLAN?**

- Keeps unused ports separate from production VLANs.
    
- Makes unused interfaces easier to identify.
    
- Provides an additional layer of network isolation.
    

The dedicated VLAN should not be used for normal user traffic. Avoid allowing it on trunk links unless there is a specific operational requirement.

## 6. Re-enable a Disabled Port

If a port is needed again, enable it with `no shutdown`.

Example:

```
configure terminal

interface fastEthernet 0/37
no shutdown
exit

end
```

If the port belongs to the unused VLAN, remember to assign it to the correct production VLAN before connecting an authorized device.

## 7. Verify the Configuration

### Check interface status

```
show interfaces status
```

Administratively disabled ports should display:

```
disabled
```

### Check interface configuration

```
show running-config interface fastEthernet 0/37
```

### Check VLAN assignments

```
show vlan brief
```

### Check all interfaces

```
show ip interface brief
```

## 8. Save the Configuration

After verifying the changes:

```
copy running-config startup-config
```

Or:

```
write memory
```

## 9. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Port remains connected|Wrong interface selected|Verify the interface number|
|Port does not enable|Port configuration issue|Check interface configuration|
|Port is in the wrong VLAN|Incorrect VLAN assignment|Configure the correct access VLAN|
|Port becomes active unexpectedly|`no shutdown` was configured|Reapply `shutdown` if unused|
|Network connectivity is lost|An active port was disabled|Re-enable the correct interface|

Useful commands:

```
show interfaces status
show interfaces description
show running-config
show vlan brief
show ip interface brief
```

## 10. Best Practices

- Identify unused ports before making changes.
    
- Never disable active user ports or network uplinks.
    
- Use interface descriptions such as `UNUSED-PORT`.
    
- Place unused ports in a dedicated VLAN.
    
- Administratively shut down unused interfaces.
    
- Keep a record of disabled ports.
    
- Review unused ports periodically.
    
- Save the configuration after changes.
    

## 11. Lab Example

For a Cisco Catalyst 2960 switch:

1. Identify unused interfaces with `show interfaces status`.
    
2. Confirm which ports are not required.
    
3. Create VLAN 998 named `UNUSED_PORTS`.
    
4. Assign confirmed unused ports to VLAN 998.
    
5. Configure descriptions.
    
6. Apply `shutdown`.
    
7. Verify the result.
    
8. Save the configuration.
    

Example verification:

```
show vlan brief
show interfaces status
show running-config
```

## Related Notes

- [[Enable and Disable Switch Ports]]
    
- [[Configure Unused Ports]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Port Security]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
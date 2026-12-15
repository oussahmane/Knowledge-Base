# Configure Unused Ports

## 1. Objective

Learn how to secure unused switch ports on a Cisco Catalyst switch.

Unused ports can be potential entry points for unauthorized devices. Administratively disabling them and documenting their purpose helps reduce unnecessary network access.

This configuration is part of basic Layer 2 switch hardening.

## 2. Why Disable Unused Ports?

Disabling unused interfaces helps:

- Prevent unauthorized physical network connections.
    
- Reduce the attack surface of the switch.
    
- Avoid accidental connections.
    
- Improve network administration.
    
- Make port management easier.
    

**Best practice:** Keep unused ports administratively disabled until they are needed.

## 3. Identify Unused Ports

Before making changes, display the interface status:

```
enable
show interfaces status
```

Example:

```
Port      Name             Status       Vlan
Fa0/1     PC_ADMIN_01      connected    20
Fa0/2     PC_ADMIN_02      connected    20
Fa0/13    PC_IT_01         connected    30
Fa0/25    SERVER_01        connected    40
Fa0/45                     notconnect   1
Fa0/46                     notconnect   1
Fa0/47                     notconnect   1
Fa0/48                     notconnect   1
```

Identify ports that are genuinely unused.

**Important:** A port showing `notconnect` is not necessarily unused. It may be reserved for a device that is temporarily disconnected.

## 4. Configure a Description for Unused Ports

Descriptions make it easier to identify disabled interfaces.

Example for Fa0/45 through Fa0/48:

```
configure terminal
interface range fastEthernet 0/45 - 48
description UNUSED_PORT
end
```

You can also use individual descriptions if the ports have different purposes.

## 5. Disable Unused Ports

Disable Fa0/45 through Fa0/48:

```
configure terminal
interface range fastEthernet 0/45 - 48
shutdown
end
```

Verify:

```
show interfaces status
```

The selected interfaces should show `disabled` or an equivalent administratively down state.

## 6. Assign Unused Ports to an Unused VLAN

As an additional Layer 2 security measure, you can assign unused access ports to a dedicated VLAN that has no active access devices or Layer 3 connectivity.

For example, create VLAN 998:

```
configure terminal
vlan 998
name UNUSED_PORTS
exit
```

Assign the unused ports to VLAN 998:

```
interface range fastEthernet 0/45 - 48
switchport mode access
switchport access vlan 998
shutdown
end
```

Verify:

```
show vlan brief
show interfaces status
```

**Important:** VLAN 998 is an example. Your existing VLAN 999 is reserved for NATIVE, so do not use VLAN 999 for unused access ports.

A dedicated unused VLAN is an additional precaution, not a replacement for disabling unused interfaces.

## 7. Complete Configuration Example

Example: Secure Fa0/45 through Fa0/48.

```
configure terminal

vlan 998
name UNUSED_PORTS
exit

interface range fastEthernet 0/45 - 48
description UNUSED_PORT
switchport mode access
switchport access vlan 998
shutdown

end
copy running-config startup-config
```

## 8. Verify the Configuration

Display interface status:

```
show interfaces status
```

Display VLAN assignments:

```
show vlan brief
```

Check an individual interface:

```
show interfaces fastEthernet 0/45 switchport
```

Check its running configuration:

```
show running-config interface fastEthernet 0/45
```

Expected configuration:

```
interface FastEthernet0/45
 description UNUSED_PORT
 switchport access vlan 998
 switchport mode access
 shutdown
```

## 9. Enable a Port When Needed

When you need to use a previously disabled port, first verify that the connection is authorized.

Example: Enable Fa0/45 and assign it to VLAN 20.

```
configure terminal
interface fastEthernet 0/45
description PC_ADMIN_03
switchport mode access
switchport access vlan 20
no shutdown
end
```

Verify:

```
show interfaces status
show vlan brief
```

Save:

```
copy running-config startup-config
```

## 10. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Port remains connected|Port was not shut down|Apply `shutdown`|
|Port cannot be enabled|Configuration or physical issue|Check interface configuration and logs|
|VLAN 998 missing|VLAN was not created|Create VLAN 998|
|Device cannot connect|Port remains disabled|Use `no shutdown`|
|Device enters wrong network|Incorrect access VLAN|Verify `switchport access vlan`|
|Important device disconnected|Active port mistakenly included in range|Check interface selection and restore its configuration|

Useful commands:

```
show interfaces status
show vlan brief
show interfaces fastEthernet 0/45 switchport
show running-config
show logging
```

## 11. Best Practices

- Disable all genuinely unused access ports.
    
- Use meaningful interface descriptions.
    
- Assign unused ports to a dedicated unused VLAN when appropriate.
    
- Do not use VLAN 1 for unused ports if a dedicated VLAN is available.
    
- Never disable active uplinks, trunk ports, management ports, or production device connections.
    
- Review unused ports periodically.
    
- Document reserved ports before disabling them.
    
- Save the configuration after making changes.
    

## 12. Command Reference

|Command|Purpose|
|---|---|
|`show interfaces status`|Identify interface status|
|`interface range fa0/45 - 48`|Select multiple interfaces|
|`description UNUSED_PORT`|Document unused interfaces|
|`switchport mode access`|Configure access mode|
|`switchport access vlan 998`|Assign unused VLAN|
|`shutdown`|Disable interfaces|
|`no shutdown`|Enable interfaces|
|`show vlan brief`|Verify VLAN assignments|
|`show running-config interface fa0/45`|Verify interface configuration|
|`copy running-config startup-config`|Save configuration|

## 13. Practical Lab Exercises

### Exercise 1 — Identify Unused Ports

```
show interfaces status
```

Identify four unused FastEthernet ports.

### Exercise 2 — Create an Unused VLAN

```
configure terminal
vlan 998
name UNUSED_PORTS
end
```

### Exercise 3 — Assign and Disable Unused Ports

```
configure terminal
interface range fastEthernet 0/45 - 48
description UNUSED_PORT
switchport mode access
switchport access vlan 998
shutdown
end
```

### Exercise 4 — Verify

```
show interfaces status
show vlan brief
```

### Exercise 5 — Save

```
copy running-config startup-config
```

## 14. Related Notes

- [[Configure Interface Description]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Configure Port Security]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Save and Backup Switch Configuration]]
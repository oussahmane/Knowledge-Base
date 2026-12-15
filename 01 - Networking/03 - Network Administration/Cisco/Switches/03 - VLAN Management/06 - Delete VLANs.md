# Delete VLANs

## 1. Objective

Learn how to safely delete VLANs from a Cisco Catalyst switch using Cisco IOS commands.

Deleting a VLAN removes it from the VLAN database. Ports assigned to that VLAN lose their active VLAN membership until they are reassigned.

## 2. Verify Existing VLANs

Before deleting anything, display the VLAN database:

```
enable
show vlan brief
```

Example:

```
VLAN Name                             Status
---- -------------------------------- ---------
1    default                          active
10   MANAGEMENT                       active
20   ADMIN                             active
30   IT                                active
40   SERVERS                           active
50   GUEST                             active
60   PRINTERS                          active
99   NET-MGMT                          active
999  NATIVE                            active
```

Identify the VLAN ID you want to delete.

## 3. Delete a VLAN

Enter global configuration mode:

```
configure terminal
```

Delete VLAN 50:

```
no vlan 50
```

Exit configuration mode:

```
end
```

Verify the deletion:

```
show vlan brief
```

VLAN 50 should no longer appear.

## 4. Delete Multiple VLANs

Delete each VLAN individually:

```
configure terminal
no vlan 40
no vlan 50
no vlan 60
end
```

Verify:

```
show vlan brief
```

## 5. Reassign Ports from a Deleted VLAN

When a VLAN is deleted, ports previously assigned to it do not automatically become members of another active VLAN.

For example, if Fa0/37 belonged to VLAN 50, reassign it to VLAN 20:

```
configure terminal
interface fastEthernet 0/37
switchport mode access
switchport access vlan 20
end
```

Verify:

```
show interfaces fastEthernet 0/37 switchport
```

You can also inspect all port assignments:

```
show interfaces status
```

## 6. Remove VLAN from Trunk Allowed List

Deleting a VLAN does not necessarily remove its ID from explicitly configured trunk allowed-VLAN lists.

Remove VLAN 50 from Gi0/1:

```
configure terminal
interface gigabitEthernet 0/1
switchport trunk allowed vlan remove 50
end
```

Verify:

```
show interfaces trunk
```

Repeat on other trunk interfaces if necessary.

## 7. Delete the VLAN Database File (Advanced)

Cisco switches may store VLAN information in:

```
flash:vlan.dat
```

Inspect the flash filesystem:

```
dir flash:
```

**Warning:** Deleting `vlan.dat` removes the VLAN database, not just one VLAN. This is normally relevant during a factory reset, not ordinary VLAN management.

If you need to reset the switch, follow:

[[Reset Cisco Switch to Factory Defaults]]

Never delete the IOS image file.

## 8. Verify and Save

Display the VLAN database:

```
show vlan brief
```

Check the running configuration:

```
show running-config
```

Save the configuration:

```
copy running-config startup-config
```

## 9. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|VLAN still appears|Incorrect VLAN ID|Check `show vlan brief`|
|Port loses connectivity|Port belonged to deleted VLAN|Assign it to an existing VLAN|
|VLAN remains in trunk allowed list|VLAN ID remains configured|Use `switchport trunk allowed vlan remove`|
|VLAN missing after reload|VLAN database or configuration was not preserved|Inspect VLAN database and saved configuration|
|VLAN cannot be deleted|Invalid VLAN ID or wrong configuration mode|Use global configuration mode|

## 10. Command Reference

|Command|Purpose|
|---|---|
|`show vlan brief`|Display all VLANs|
|`no vlan 50`|Delete VLAN 50|
|`show vlan id 50`|Check VLAN 50|
|`switchport access vlan 20`|Assign port to VLAN 20|
|`switchport trunk allowed vlan remove 50`|Remove VLAN 50 from trunk allowed list|
|`dir flash:`|Inspect flash filesystem|
|`copy running-config startup-config`|Save configuration|

## 11. Best Practices

- Verify the VLAN ID before deleting it.
    
- Check which access ports use the VLAN.
    
- Check trunk allowed-VLAN lists.
    
- Avoid deleting VLAN 1 during normal VLAN cleanup.
    
- Do not delete VLAN 99 (NET-MGMT) while it is used for switch management.
    
- Do not delete VLAN 999 (NATIVE) while it is configured as the Native VLAN on active trunks.
    
- Back up the configuration before major changes.
    
- Save the configuration after completing changes.
    

## 12. Related Notes

- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Verify VLAN Configuration]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Save and Backup Switch Configuration]]
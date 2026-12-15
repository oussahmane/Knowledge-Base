# Create and Name VLANs

## 1. Objective

Create Virtual Local Area Networks (VLANs) on a Cisco switch and assign descriptive names to logically separate devices into different broadcast domains.

VLANs allow network administrators to segment a physical network into multiple logical networks, improving organization, security and traffic management.

## 2. Requirements

- Cisco Catalyst switch (e.g. WS-C2960+48PST-L)
    
- Console or SSH connection
    
- Privileged EXEC mode access
    
- VLAN IDs and names planned in advance
    

Related notes:

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Configure Hostname]]
    

## 3. Understand VLANs

A VLAN (Virtual Local Area Network) is a logical Layer 2 network that separates devices into different broadcast domains.

Example network segmentation:

|VLAN ID|VLAN Name|Purpose|
|---|---|---|
|10|MANAGEMENT|Network administration|
|20|ADMIN|Administration department|
|30|IT|IT department|
|40|SERVERS|Server infrastructure|
|50|GUEST|Guest devices|
|60|PRINTERS|Network printers|
|99|NET-MGMT|Network device management|
|999|NATIVE|Native VLAN for trunk links|

## 4. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 5. Enter Global Configuration Mode

```
Switch# configure terminal
Switch(config)#
```

## 6. Create and Name VLANs

The general syntax is:

```
Switch(config)# vlan VLAN_ID
Switch(config-vlan)# name VLAN_NAME
Switch(config-vlan)# exit
```

### Create VLAN 10 – MANAGEMENT

```
Switch(config)# vlan 10
Switch(config-vlan)# name MANAGEMENT
Switch(config-vlan)# exit
```

### Create VLAN 20 – ADMIN

```
Switch(config)# vlan 20
Switch(config-vlan)# name ADMIN
Switch(config-vlan)# exit
```

### Create VLAN 30 – IT

```
Switch(config)# vlan 30
Switch(config-vlan)# name IT
Switch(config-vlan)# exit
```

### Create VLAN 40 – SERVERS

```
Switch(config)# vlan 40
Switch(config-vlan)# name SERVERS
Switch(config-vlan)# exit
```

### Create VLAN 50 – GUEST

```
Switch(config)# vlan 50
Switch(config-vlan)# name GUEST
Switch(config-vlan)# exit
```

### Create VLAN 60 – PRINTERS

```
Switch(config)# vlan 60
Switch(config-vlan)# name PRINTERS
Switch(config-vlan)# exit
```

### Create VLAN 99 – NET-MGMT

```
Switch(config)# vlan 99
Switch(config-vlan)# name NET-MGMT
Switch(config-vlan)# exit
```

### Create VLAN 999 – NATIVE

```
Switch(config)# vlan 999
Switch(config-vlan)# name NATIVE
Switch(config-vlan)# exit
```

## 7. Verify VLAN Configuration

Exit configuration mode:

```
Switch(config)# end
```

Display all VLANs:

```
Switch# show vlan brief
```

Expected output:

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   MANAGEMENT                       active
20   ADMIN                            active
30   IT                               active
40   SERVERS                          active
50   GUEST                            active
60   PRINTERS                         active
99   NET-MGMT                         active
999  NATIVE                           active
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

Note: Port assignments depend on the switch configuration. Newly created VLANs initially have no access ports assigned.

## 8. Display a Specific VLAN

To inspect VLAN 20:

```
Switch# show vlan id 20
```

To inspect VLAN information:

```
Switch# show vlan
```

## 9. Rename an Existing VLAN

Enter VLAN configuration mode:

```
Switch# configure terminal
Switch(config)# vlan 20
Switch(config-vlan)# name ADMINISTRATION
Switch(config-vlan)# exit
Switch(config)# end
```

Verify:

```
Switch# show vlan brief
```

## 10. Delete a VLAN

To remove VLAN 50:

```
Switch# configure terminal
Switch(config)# no vlan 50
Switch(config)# end
```

Verify removal:

```
Switch# show vlan brief
```

Important: Deleting a VLAN removes its VLAN database entry. Ports previously assigned to that VLAN become inactive from a VLAN membership perspective until reassigned.

## 11. Save Configuration

Save the VLAN configuration:

```
Switch# copy running-config startup-config
```

Alternative:

```
Switch# write memory
```

Note: On this Catalyst 2960+, VLAN database information may be stored separately in `vlan.dat`. Keep an appropriate backup of the VLAN database as well as the switch configuration.

## 12. Important Commands Reference

|Command|Purpose|
|---|---|
|`configure terminal`|Enter global configuration mode|
|`vlan 10`|Create or enter VLAN 10|
|`name MANAGEMENT`|Assign VLAN name|
|`exit`|Exit current configuration mode|
|`end`|Return to privileged EXEC mode|
|`show vlan brief`|Display VLAN summary|
|`show vlan`|Display VLAN information|
|`show vlan id 20`|Display a specific VLAN|
|`no vlan 50`|Delete VLAN 50|
|`copy running-config startup-config`|Save configuration|
|`write memory`|Alternative save command|

## 13. Troubleshooting

### VLAN Does Not Appear

Check:

```
Switch# show vlan brief
```

Verify that the VLAN was created successfully.

### VLAN Exists but Has No Ports

This is normal when creating a VLAN.

Ports must be assigned separately:

```
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
```

Related note: [[Assign Access Ports to VLANs]]

### VLAN Configuration Disappears After Reset

Check whether the VLAN database was erased:

```
Switch# dir flash:
```

On this switch, VLAN information may be stored in `vlan.dat`.

## 14. Related Notes

- [[Configure Management IP Address]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Verify VLAN Configuration]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Save and Backup Switch Configuration]]
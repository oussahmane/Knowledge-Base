# Assign Access Ports to VLANs

## 1. Objective

Assign physical switch ports to VLANs in order to connect devices to their appropriate logical networks.

An access port belongs to a single VLAN and is typically used to connect:

- Desktop computers
    
- Laptops
    
- Printers
    
- Servers
    
- Other end devices
    

## 2. Requirements

- Cisco Catalyst switch (e.g. WS-C2960+48PST-L)
    
- Existing VLANs
    
- Console or SSH access
    
- Privileged EXEC mode access
    

Related notes:

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Create and Name VLANs]]
    

## 3. Understand Access Ports

An access port carries traffic for one assigned VLAN.

Example network segmentation:

|VLAN ID|VLAN Name|Assigned Ports|
|---|---|---|
|10|MANAGEMENT|Fa0/1–Fa0/4|
|20|ADMIN|Fa0/5–Fa0/12|
|30|IT|Fa0/13–Fa0/24|
|40|SERVERS|Fa0/25–Fa0/36|
|50|GUEST|Fa0/37–Fa0/40|
|60|PRINTERS|Fa0/41–Fa0/44|
|99|NET-MGMT|As required|
|999|NATIVE|Not normally assigned to end-device access ports|

These are example assignments. Adapt them to your actual network design.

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

## 6. Assign a Single Port to a VLAN

Example: Assign FastEthernet 0/1 to VLAN 20.

```
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit
```

The port is now configured as an access port belonging to VLAN 20.

## 7. Assign Multiple Ports to a VLAN

Use `interface range` to configure several ports simultaneously.

Example: Assign Fa0/1 through Fa0/12 to VLAN 20.

```
Switch(config)# interface range fastethernet 0/1-12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# exit
```

## 8. Configure Your Lab VLAN Port Assignments

Example configuration for the Catalyst 2960+ with 48 FastEthernet ports.

### VLAN 10 – MANAGEMENT

```
Switch(config)# interface range fastethernet 0/1-4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# exit
```

### VLAN 20 – ADMIN

```
Switch(config)# interface range fastethernet 0/5-12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# exit
```

### VLAN 30 – IT

```
Switch(config)# interface range fastethernet 0/13-24
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# exit
```

### VLAN 40 – SERVERS

```
Switch(config)# interface range fastethernet 0/25-36
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 40
Switch(config-if-range)# exit
```

### VLAN 50 – GUEST

```
Switch(config)# interface range fastethernet 0/37-40
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 50
Switch(config-if-range)# exit
```

### VLAN 60 – PRINTERS

```
Switch(config)# interface range fastethernet 0/41-44
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 60
Switch(config-if-range)# exit
```

**Note:** These assignments are an example port plan. Keep unused ports unassigned to user VLANs and secure them according to your network policy. VLAN 99 is intended for management and VLAN 999 for native trunk traffic in this design, not ordinary end-device access.

## 9. Verify VLAN Port Assignments

Display VLANs and their assigned ports:

```
Switch# show vlan brief
```

Example:

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   MANAGEMENT                       active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
20   ADMIN                            active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
30   IT                               active    Fa0/13, Fa0/14, Fa0/15
40   SERVERS                          active    Fa0/25, Fa0/26, Fa0/27
50   GUEST                            active    Fa0/37, Fa0/38, Fa0/39
60   PRINTERS                         active    Fa0/41, Fa0/42, Fa0/43
```

Check a specific interface:

```
Switch# show interfaces fastethernet 0/1 switchport
```

Check all interface statuses:

```
Switch# show interfaces status
```

## 10. Change a Port's VLAN

To move Fa0/1 from VLAN 20 to VLAN 30:

```
Switch# configure terminal
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport access vlan 30
Switch(config-if)# end
```

Verify:

```
Switch# show vlan brief
```

## 11. Reset a Port to Default VLAN

To return Fa0/1 to VLAN 1:

```
Switch# configure terminal
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport access vlan 1
Switch(config-if)# end
```

## 12. Save Configuration

Save the configuration:

```
Switch# copy running-config startup-config
```

Alternative:

```
Switch# write memory
```

## 13. Troubleshooting

### VLAN Does Not Exist

Check:

```
Switch# show vlan brief
```

Create the missing VLAN before assigning the port.

Related note: [[Create and Name VLANs]]

### Port Is Assigned to the Wrong VLAN

Check:

```
Switch# show interfaces fastethernet 0/1 switchport
```

Correct the assignment:

```
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport access vlan 20
```

### Port Is Administratively Down

Check:

```
Switch# show interfaces status
```

If appropriate, enable it:

```
Switch(config)# interface fastethernet 0/1
Switch(config-if)# no shutdown
```

### Devices in Different VLANs Cannot Communicate

This is normal Layer 2 behavior. Communication between different VLANs requires inter-VLAN routing through a router or Layer 3 switch.

Related note: [[Inter-VLAN Routing]]

## 14. Important Commands Reference

|Command|Purpose|
|---|---|
|`interface fa0/1`|Select a single interface|
|`interface range fa0/1-12`|Select multiple interfaces|
|`switchport mode access`|Configure access mode|
|`switchport access vlan 20`|Assign port to VLAN 20|
|`switchport access vlan 1`|Return port to VLAN 1|
|`show vlan brief`|Display VLAN membership|
|`show interfaces status`|Display interface status|
|`show interfaces fa0/1 switchport`|Inspect switchport configuration|
|`no shutdown`|Enable an interface|
|`copy running-config startup-config`|Save configuration|

## 15. Related Notes

- [[Create and Name VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Management IP Address]]
    
- [[Configure Port Security]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Inter-VLAN Routing]]
    
- [[Verify VLAN Configuration]]
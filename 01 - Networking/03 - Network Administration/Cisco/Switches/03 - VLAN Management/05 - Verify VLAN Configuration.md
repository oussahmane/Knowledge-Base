# Verify VLAN Configuration

## 1. Objective

Verify VLAN configuration on a Cisco Catalyst switch and ensure that:

- All required VLANs exist.
    
- VLAN names and IDs are correct.
    
- Access ports belong to the correct VLANs.
    
- Trunk ports are operational.
    
- Native VLAN settings match on both ends.
    
- The required VLANs are allowed across trunk links.
    

## 2. Display All VLANs

Use the following command:

```
show vlan brief
```

Example output:

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------
1    default                          active
10   MANAGEMENT                       active
20   ADMIN                             active    Fa0/1, Fa0/2
30   IT                                active    Fa0/13, Fa0/14
40   SERVERS                           active    Fa0/25, Fa0/26
50   GUEST                             active
60   PRINTERS                          active
99   NET-MGMT                          active
999  NATIVE                            active
```

This command displays:

- VLAN ID.
    
- VLAN name.
    
- VLAN status.
    
- Access ports assigned to each VLAN.
    

**Note:** Trunk ports normally do not appear in the port lists of `show vlan brief`.

## 3. Verify a Specific VLAN

To display information about VLAN 20:

```
show vlan id 20
```

To verify VLAN 999:

```
show vlan id 999
```

Check that the VLAN exists, has the correct name, and is active.

## 4. Verify Access Port Assignments

Display interface status and VLAN assignments:

```
show interfaces status
```

Example:

```
Port      Name        Status       Vlan
Fa0/1                 connected    20
Fa0/2                 connected    20
Fa0/13                connected    30
Fa0/14                connected    30
Fa0/25                connected    40
Gi0/1                 connected    trunk
```

Check an individual interface:

```
show interfaces fastEthernet 0/1 switchport
```

Look for:

```
Administrative Mode: static access
Operational Mode: static access
Access Mode VLAN: 20 (ADMIN)
```

This confirms that Fa0/1 is configured as an access port in VLAN 20.

## 5. Verify Trunk Ports

Display all active trunk interfaces:

```
show interfaces trunk
```

Example:

```
Port      Mode     Encapsulation  Status     Native vlan
Gi0/1     on       802.1q         trunking   999
Gi0/2     on       802.1q         trunking   999
```

This command also displays:

- VLANs allowed on the trunk.
    
- VLANs allowed and active in the management domain.
    
- VLANs forwarding and not pruned.
    

Check a specific trunk interface:

```
show interfaces gigabitEthernet 0/1 switchport
```

Verify that:

- Administrative Mode is trunk.
    
- Operational Mode is trunk.
    
- Native VLAN is 999.
    
- Allowed VLANs match your configuration.
    

## 6. Verify Native VLAN

Check the Native VLAN using:

```
show interfaces trunk
```

Expected result:

```
Port      Native vlan
Gi0/1     999
```

You can also use:

```
show interfaces gigabitEthernet 0/1 switchport
```

Look for:

```
Trunking Native Mode VLAN: 999
```

**Important:** The Native VLAN must match on both ends of the trunk.

## 7. Verify VLAN Configuration in Running Configuration

Display the complete running configuration:

```
show running-config
```

Display VLAN-related configuration:

```
show running-config | section vlan
```

Display a specific interface configuration:

```
show running-config interface gigabitEthernet 0/1
```

Check whether the VLAN and trunk commands are configured correctly.

## 8. Verify VLAN Database

Display VLAN information:

```
show vlan
```

Check the flash filesystem:

```
dir flash:
```

On this switch, the VLAN database may be stored in:

```
flash:vlan.dat
```

Do not delete this file during normal VLAN verification. It contains VLAN database information.

## 9. Verify Connectivity Between VLAN Devices

Devices in the same VLAN should be able to communicate if their IP configuration and physical connectivity are correct.

Example:

|Device|VLAN|IP Address|
|---|---|---|
|PC1|20|192.168.20.10|
|PC2|20|192.168.20.11|
|PC3|30|192.168.30.10|

From PC1, test PC2:

```
ping 192.168.20.11
```

If both devices are correctly configured in VLAN 20, they should be able to communicate.

**Important:** Communication between different VLANs requires Layer 3 routing, such as a router or Layer 3 switch with inter-VLAN routing configured.

## 10. Troubleshooting

|Problem|Possible cause|Verification / Solution|
|---|---|---|
|VLAN missing|VLAN was not created|`show vlan brief`|
|Incorrect VLAN name|Wrong name configured|`show vlan id 20`|
|Port in wrong VLAN|Incorrect access VLAN|`show interfaces fa0/1 switchport`|
|Trunk not active|Interface down or not configured as trunk|`show interfaces trunk`|
|VLAN traffic not passing|VLAN not allowed on trunk|Check allowed VLAN list|
|Native VLAN mismatch|Different native VLANs|Compare both trunk configurations|
|Devices cannot communicate|Incorrect IP or VLAN assignment|Check port and IP configuration|
|VLAN exists but has no active ports|No active access ports or trunk carrying it|Check interface status and trunk output|

## 11. Complete Verification Checklist

Use this checklist after configuring VLANs:

- All required VLANs exist.
    
- VLAN IDs are correct.
    
- VLAN names are correct.
    
- VLANs show active status.
    
- Access ports belong to the correct VLANs.
    
- Trunk ports are operational.
    
- Native VLAN is 999 on both trunk ends.
    
- Required VLANs are allowed on trunk links.
    
- Devices in the same VLAN can communicate.
    
- Configuration has been saved.
    

## 12. Useful Verification Commands

|Command|Purpose|
|---|---|
|`show vlan brief`|Display all VLANs and access ports|
|`show vlan id 20`|Display a specific VLAN|
|`show interfaces status`|Display interface status and VLAN|
|`show interfaces trunk`|Display trunk interfaces|
|`show interfaces fa0/1 switchport`|Verify access port configuration|
|`show interfaces gi0/1 switchport`|Verify trunk configuration|
|`show running-config`|Display running configuration|
|`show running-config interface gi0/1`|Display interface configuration|
|`dir flash:`|Inspect switch flash files|

## 13. Related Notes

- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Management IP Address]]
    
- [[Save and Backup Switch Configuration]]
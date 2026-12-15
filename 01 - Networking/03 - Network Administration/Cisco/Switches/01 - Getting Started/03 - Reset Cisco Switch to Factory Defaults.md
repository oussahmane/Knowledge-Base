# Reset Cisco Switch to Factory Defaults

## 1. Objective

Reset a Cisco switch to its factory-default configuration by erasing the startup configuration, removing the VLAN database (if present), and reloading the switch.

## 2. Requirements

- Arch Linux
    
- Cisco Catalyst switch (WS-C2960+48PST-L)
    
- USB console cable
    
- Picocom
    
- Access to the switch CLI
    

## 3. Connect to the Switch

Identify the USB serial device:

```
ls /dev/ttyUSB*
```

Check USB detection:

```
sudo dmesg | tail -30
```

Connect using Picocom:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

Press Enter to access the CLI.

Related note: [[Connect to Cisco Switch Using Arch Linux]]

## 4. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 5. Erase Startup Configuration

Execute:

```
Switch# erase startup-config
```

Confirm when prompted:

```
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm]
```

Press Enter.

Expected output:

```
[OK]
Erase of nvram: complete
```

Alternative command:

```
Switch# write erase
```

Both commands erase the saved startup configuration.

## 6. Check Flash Filesystem

Inspect the switch flash filesystem:

```
Switch# dir flash:
```

Look for:

```
vlan.dat
```

The IOS image is also stored in flash. Do not delete the IOS image.

Example IOS image:

```
c2960-lanbasek9-mz.152-4.E8.bin
```

## 7. Delete VLAN Database

If `vlan.dat` exists, execute:

```
Switch# delete flash:vlan.dat
```

When prompted:

```
Delete filename [vlan.dat]?
```

Press Enter.

Then:

```
Delete flash:/vlan.dat? [confirm]
```

Press Enter again.

If the following error appears:

```
%Error deleting flash:/vlan.dat (No such file or directory)
```

The file does not exist, so there is nothing to delete.

Verify flash contents:

```
Switch# dir flash:
```

**Note:** In my reset procedure, `vlan.dat` was absent from flash.

## 8. Reload the Switch

Execute:

```
Switch# reload
```

If prompted:

```
System configuration has been modified. Save? [yes/no]:
```

Answer:

```
no
```

Confirm the reload by pressing Enter.

**Important:** Do not save the configuration when performing a factory reset.

## 9. Skip Initial Configuration Dialog

After the switch reboots, the following prompt appears:

```
Would you like to enter the initial configuration dialog? [yes/no]:
```

Enter:

```
no
```

The switch returns to the normal CLI:

```
Switch>
```

Enter privileged mode:

```
Switch> enable
Switch#
```

An enable secret warning may appear. It is informational and does not prevent the reset.

## 10. Verify Factory Reset

### Check VLAN Configuration

```
Switch# show vlan brief
```

Expected VLANs:

|VLAN ID|Name|
|---|---|
|1|default|
|1002|fddi-default|
|1003|token-ring-default|
|1004|fddinet-default|
|1005|trnet-default|

All custom VLANs should be removed.

All FastEthernet and GigabitEthernet ports should return to VLAN 1.

### Check Startup Configuration

```
Switch# show startup-config
```

The startup configuration should be empty or absent.

### Check Running Configuration

```
Switch# show running-config
```

Inspect the active default configuration.

### Check Switch Information

```
Switch# show version
```

Verify the switch model and IOS version.

## 11. Reset Procedure Summary

Execute the following commands in order:

```
Switch> enable

Switch# erase startup-config

Switch# dir flash:

Switch# delete flash:vlan.dat

Switch# reload
```

If `vlan.dat` does not exist, skip its deletion.

During reload, answer `no` when asked to save the modified configuration.

After reboot, answer `no` to the initial configuration dialog.

Verify:

```
Switch> enable
Switch# show vlan brief
Switch# show startup-config
```

## 12. Important Commands Reference

|Command|Purpose|
|---|---|
|`enable`|Enter privileged EXEC mode|
|`erase startup-config`|Erase startup configuration|
|`write erase`|Alternative startup configuration erase|
|`dir flash:`|List flash filesystem contents|
|`delete flash:vlan.dat`|Delete VLAN database if present|
|`reload`|Restart the switch|
|`show vlan brief`|Verify VLAN configuration|
|`show startup-config`|Verify saved configuration|
|`show running-config`|Inspect active configuration|
|`show version`|Display switch model and IOS version|

## 13. Switch Information

|Parameter|Value|
|---|---|
|Manufacturer|Cisco|
|Model|WS-C2960+48PST-L|
|Series|Catalyst 2960+|
|IOS Version|15.2(4)E8|
|IOS Image|C2960-LANBASEK9-M|
|FastEthernet Ports|48|
|GigabitEthernet Ports|4|
|Host OS|Arch Linux|
|Terminal|Picocom|

## 14. Related Notes

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Configure Cisco Switch Hostname]]
    
- [[Create and Name VLANs]]
    
- [[Save and Backup Switch Configuration]]
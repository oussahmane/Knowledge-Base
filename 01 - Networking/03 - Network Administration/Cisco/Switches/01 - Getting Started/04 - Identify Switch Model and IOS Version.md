# Identify Switch Model and IOS Version

## 1. Objective

Identify Cisco switch hardware and software information to understand the device specifications, installed IOS version and available interfaces.

## 2. Requirements

- Cisco switch (e.g. Catalyst WS-C2960+48PST-L)
    
- Console connection or SSH access
    
- Access to privileged EXEC mode
    

Related note: [[Connect to Cisco Switch Using Arch Linux]]

## 3. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 4. Display Switch Information

Execute:

```
Switch# show version
```

This command displays:

- Cisco IOS software version.
    
- Switch model and hardware information.
    
- IOS image filename.
    
- System uptime.
    
- Processor and memory information.
    
- Number and types of interfaces.
    
- Base Ethernet MAC address.
    
- Last reset reason.
    

### Example Output

Based on the Cisco Catalyst switch used in my lab:

```
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M),
Version 15.2(4)E8, RELEASE SOFTWARE (fc3)

cisco WS-C2960+48PST-L
48 FastEthernet interfaces
4 Gigabit Ethernet interfaces
```

## 5. Identify Hardware Model

```
Switch# show version
```

Look for:

```
Model number : WS-C2960+48PST-L
```

This identifies the physical switch model.

## 6. Identify IOS Version

```
Switch# show version
```

Look for:

```
Cisco IOS Software, C2960 Software
Version 15.2(4)E8
```

The IOS version indicates the software currently running on the switch.

## 7. Identify IOS Image

```
Switch# show version
```

Look for the system image information:

```
System image file is "flash:/c2960-lanbasek9-mz.152-4.E8.bin"
```

You can also inspect the flash filesystem:

```
Switch# dir flash:
```

This displays files stored in the switch's flash memory.

## 8. Identify Serial Number and Hardware Details

```
Switch# show version
```

Look for:

```
Processor board ID FOC2308Y00W
Motherboard assembly number
Power supply part number
Motherboard serial number
System serial number
```

These details help identify and document the physical device.

## 9. Display Interface Information

Display a summary of interface IP addresses and operational status:

```
Switch# show ip interface brief
```

Display interface status:

```
Switch# show interfaces status
```

Display detailed interface information:

```
Switch# show interfaces
```

## 10. Quick Reference

|Command|Purpose|
|---|---|
|`show version`|Display model, IOS version and hardware information|
|`dir flash:`|List files stored in flash memory|
|`show ip interface brief`|Display interface IP and status summary|
|`show interfaces status`|Display interface status and VLAN assignment|
|`show interfaces`|Display detailed interface information|
|`show inventory`|Display hardware inventory, if supported|

## 11. Lab Switch Information

My physical Cisco switch:

|Parameter|Value|
|---|---|
|Manufacturer|Cisco|
|Product Series|Catalyst 2960+|
|Model|WS-C2960+48PST-L|
|IOS Version|15.2(4)E8|
|IOS Image|C2960-LANBASEK9-M|
|FastEthernet Interfaces|48|
|GigabitEthernet Interfaces|4|
|Processor|PowerPC405|
|RAM|128 MB|

## 12. Related Notes

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Cisco Switch Show Commands Reference]]
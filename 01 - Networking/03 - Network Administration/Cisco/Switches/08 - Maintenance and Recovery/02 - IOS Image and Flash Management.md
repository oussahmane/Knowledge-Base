# IOS Image and Flash Management

## 1. Overview

Cisco switches store their IOS software image in flash memory. The IOS image is loaded during the boot process.

On the **Cisco Catalyst WS-C2960+48PST-L**, the flash contains the IOS image and other system files.

Example IOS image:

```
c2960-lanbasek9-mz.152-4.E8.bin
```

**Important:** Never delete or overwrite the currently working IOS image unless you have verified that another valid image is available and the switch can boot from it.

## 2. Display Flash Contents

List files stored in flash:

```
Switch# dir flash:
```

Example output:

```
Directory of flash:/

    2  -rwx  15000000  c2960-lanbasek9-mz.152-4.E8.bin
    3  -rwx  1234      config.text
    4  -rwx  1234      private-config.text

32514048 bytes total
15000000 bytes used
17514048 bytes available
```

The exact files and sizes depend on the switch.

## 3. Check Flash Capacity

```
Switch# show flash:
```

Or:

```
Switch# dir flash:
```

Look at:

- Total flash capacity.
    
- Used space.
    
- Available space.
    
- IOS image filename.
    
- Other stored files.
    

Before copying a new IOS image, verify that sufficient free space is available.

## 4. Identify the Current IOS Image

Display the running IOS version:

```
Switch# show version
```

Look for:

```
Cisco IOS Software, C2960 Software
Version 15.2(4)E8
```

You can also inspect the boot variable:

```
Switch# show boot
```

Depending on IOS support, inspect the configuration:

```
Switch# show running-config | include boot
```

Example:

```
boot system flash:/c2960-lanbasek9-mz.152-4.E8.bin
```

The configured boot path should point to a valid IOS image.

## 5. Check the Boot Configuration

Enter privileged EXEC mode:

```
Switch> enable
```

Display boot information:

```
Switch# show boot
```

If supported, configure a specific image:

```
Switch# configure terminal
Switch(config)# boot system flash:/c2960-lanbasek9-mz.152-4.E8.bin
Switch(config)# end
Switch# copy running-config startup-config
```

Use the exact filename shown by `dir flash:`. Do not copy the example filename blindly.

## 6. Backup the Current IOS Image

Before performing an upgrade, preserve a copy of the working IOS image on a separate machine or trusted TFTP server.

Example using TFTP:

```
Switch# copy flash: tftp:
```

Follow the prompts:

```
Source filename []? c2960-lanbasek9-mz.152-4.E8.bin
Address or name of remote host []? 192.168.99.10
Destination filename []? c2960-lanbasek9-mz.152-4.E8.bin
```

The server must be reachable and have sufficient storage.

**Security note:** TFTP does not encrypt traffic or authenticate users. Use it only on a trusted management network.

## 7. Copy a New IOS Image to Flash

Obtain an IOS image that is specifically compatible with your switch model and hardware.

For this switch, verify compatibility with:

- Model: WS-C2960+48PST-L
    
- IOS platform: Catalyst 2960
    
- Image feature set: LAN Base
    
- Hardware and bootloader requirements.
    

Copy the image from a TFTP server:

```
Switch# copy tftp: flash:
```

Example prompts:

```
Address or name of remote host []? 192.168.99.10
Source filename []? new-ios-image.bin
Destination filename []? new-ios-image.bin
```

Wait for the transfer to finish.

Do not interrupt the transfer or power off the switch.

## 8. Verify the New IOS Image

After copying:

```
Switch# dir flash:
```

Check that the new file exists and its size looks correct.

If supported, verify the image checksum against the value published by Cisco:

```
Switch# verify /md5 flash:new-ios-image.bin
```

Compare the calculated checksum with the official checksum for that exact image.

A successful file transfer alone does not prove that the image is valid.

## 9. Configure the New IOS Image for Boot

Only after verifying the new image:

```
Switch# configure terminal
Switch(config)# no boot system
Switch(config)# boot system flash:/new-ios-image.bin
Switch(config)# end
```

Verify the boot configuration:

```
Switch# show boot
```

Save the configuration:

```
Switch# copy running-config startup-config
```

**Important:** Keep the old working IOS image in flash until the new image has booted successfully and has been tested.

## 10. Reload the Switch

A reload is required to boot into the newly selected IOS image.

Before reloading:

1. Confirm the new image exists.
    
2. Verify its checksum.
    
3. Confirm the boot path.
    
4. Save the configuration.
    
5. Ensure you have console access in case the switch fails to boot.
    

Reload:

```
Switch# reload
```

Confirm the reload when prompted.

After startup, verify:

```
Switch# show version
Switch# show boot
Switch# dir flash:
```

Check that the switch is running the expected IOS version.

## 11. Delete an Old IOS Image

Only consider deleting an old image after the new IOS has booted successfully and passed your tests.

First, inspect flash:

```
Switch# dir flash:
```

Delete only the exact old image filename:

```
Switch# delete flash:old-ios-image.bin
```

Confirm the filename carefully before accepting the deletion.

Then verify:

```
Switch# dir flash:
```

**Never delete:**

- The currently running IOS image.
    
- The only bootable IOS image.
    
- Files whose purpose you do not understand.
    
- Configuration or system files just to free up space.
    

If you are uncertain, leave the files untouched.

## 12. Useful Flash Management Commands

|Command|Purpose|
|---|---|
|`dir flash:`|List flash contents|
|`show flash:`|Display flash information, if supported|
|`show version`|Display IOS version|
|`show boot`|Display boot information|
|`show running-config`|Inspect active configuration|
|`copy flash: tftp:`|Back up a flash file|
|`copy tftp: flash:`|Copy a file into flash|
|`verify /md5 flash:FILE`|Calculate image MD5 checksum, if supported|
|`delete flash:FILE`|Delete a specified file|
|`reload`|Restart the switch|

Use `?` to check command availability and syntax:

```
Switch# show ?
Switch# copy ?
Switch# verify ?
```

## 13. Troubleshooting

### IOS Image Not Found

Check the flash contents:

```
Switch# dir flash:
```

Verify that the boot configuration references the exact filename.

### Not Enough Flash Space

Inspect available storage:

```
Switch# dir flash:
```

Do not delete unknown files. Identify what is using the storage and preserve the current bootable image.

### Switch Boots into an Unexpected IOS Version

Check:

```
Switch# show version
Switch# show boot
```

Inspect the boot variable and confirm which image was loaded.

### Image Transfer Fails

Check:

- TFTP server availability.
    
- IP connectivity between the switch and server.
    
- Correct source filename.
    
- TFTP server permissions.
    
- Available flash space.
    
- Network access and VLAN configuration.
    

### Checksum Does Not Match

Do not use the image. Recheck the source file and transfer, then compare the checksum against the official Cisco value.

## 14. Practical Lab

Inspect the current IOS and flash storage without modifying anything:

```
Switch> enable

Switch# show version
Switch# show boot
Switch# dir flash:
Switch# show running-config | include boot
```

Record:

|Information|Value|
|---|---|
|Switch model|WS-C2960+48PST-L|
|IOS version|15.2(4)E8|
|IOS image filename|`c2960-lanbasek9-mz.152-4.E8.bin`|
|Flash capacity|Check with `dir flash:`|
|Available flash space|Check with `dir flash:`|
|Boot image|Check with `show boot`|

This inspection lab does not modify the switch.

## 15. Best Practices

- Always keep a verified copy of the working IOS image.
    
- Download images only from official Cisco sources.
    
- Verify hardware and software compatibility before upgrading.
    
- Check flash space before transferring files.
    
- Verify image checksums whenever possible.
    
- Keep console access available during upgrades.
    
- Save the configuration before reloading.
    
- Never delete the only bootable IOS image.
    
- Keep backups on another machine, not only in switch flash.
    
- Avoid upgrading a production switch without a recovery plan.
    

## Related Notes

- [[Identify Switch Model and IOS Version]]
    
- [[Save and Backup Switch Configuration]]
    
- [[Backup and Restore Configuration]]
    
- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Troubleshoot Interface Errors]]
    
- [[Show Commands Reference]]
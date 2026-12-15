# Upgrade Cisco IOS

## 1. Overview

Cisco IOS upgrades install a newer operating system image on a switch.

This guide focuses on the Cisco Catalyst **WS-C2960+48PST-L**, currently running:

|Property|Current value|
|---|---|
|Model|WS-C2960+48PST-L|
|IOS version|15.2(4)E8|
|Image family|C2960 LAN Base|
|Current image|`c2960-lanbasek9-mz.152-4.E8.bin`|

The upgrade process involves:

1. Identifying the switch and current IOS.
    
2. Selecting a compatible IOS release.
    
3. Backing up the configuration and current IOS image.
    
4. Preparing a TFTP server.
    
5. Downloading and installing the new image.
    
6. Verifying the installation.
    

**Important:** An IOS upgrade interrupts network connectivity and may cause configuration or compatibility issues. Perform it only when you have console access and a recovery plan.

## 2. Check the Current IOS Version

Connect to the switch through the console:

```
Switch> enable
Switch# show version
```

Check the installed image:

```
Switch# dir flash:
```

Check the boot configuration:

```
Switch# show boot
```

Record the current IOS version, image filename and boot configuration before making changes.

## 3. Select a Compatible IOS Image

Download IOS software only from the official Cisco website:

[Cisco Software Download](https://software.cisco.com/download/home)

Find the software for the exact switch model and verify:

- Hardware compatibility with WS-C2960+48PST-L.
    
- LAN Base feature set compatibility.
    
- Supported upgrade path from the current release.
    
- Required flash memory and DRAM.
    
- Release notes, limitations and security advisories.
    
- Image integrity and published checksum.
    

For this switch, consult:

[Cisco Catalyst 2960-Plus IOS 15.2(4)E Release Notes](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/releasenotes/rn-1524e-2960-c-plus.html)

**Important:** Cisco may provide different image formats. The `archive download-sw` procedure below expects a compatible `.tar` software package, not simply a `.bin` file. Do not assume that an image for another Catalyst 2960 model will work.

## 4. Back Up the Configuration

Before upgrading, save the running configuration:

```
Switch# copy running-config startup-config
```

Verify:

```
Switch# show startup-config
```

Back up the configuration to a TFTP server:

```
Switch# copy startup-config tftp:
```

Example:

```
Address or name of remote host []? 192.168.99.10
Destination filename []? switch-config-backup.cfg
```

Keep the backup somewhere separate from the switch.

## 5. Back Up the Existing IOS Image

Check the current image:

```
Switch# dir flash:
```

Upload the existing IOS image to your TFTP server:

```
Switch# copy flash: tftp:
```

Example:

```
Source filename []? c2960-lanbasek9-mz.152-4.E8.bin
Address or name of remote host []? 192.168.99.10
Destination filename []? c2960-lanbasek9-mz.152-4.E8.bin
```

Verify that the backup exists on the server.

**Do not delete the existing image.**

## 6. Prepare a TFTP Server on Arch Linux

Install a TFTP server:

```
sudo pacman -S tftp-hpa
```

Check the available package and service details for your Arch installation:

```
pacman -Qi tftp-hpa
```

Configure the TFTP service according to the installed package's documentation. Create a dedicated directory for IOS files and ensure the TFTP service account can access it.

Place the Cisco IOS `.tar` package in the TFTP root directory.

Check the server's IP address:

```
ip -4 addr
```

For example:

```
192.168.99.10
```

Ensure the switch has IP connectivity to the server.

From the switch:

```
Switch# ping 192.168.99.10
```

A successful ping confirms basic IP connectivity, but does not guarantee that TFTP transfers are permitted.

## 7. Check Flash Space

Before downloading the new image:

```
Switch# dir flash:
```

Check:

- Total flash capacity.
    
- Available flash space.
    
- Existing IOS image.
    
- Other files stored in flash.
    

The new image must fit in flash memory.

**Recommended:** Prefer a procedure that retains the existing image during the download when sufficient space is available.

If there is insufficient space, stop and investigate. Do not delete the working IOS image just to make room.

## 8. Upgrade IOS Using Archive Download

Cisco recommends using `archive download-sw` for downloading and installing software image packages on this platform.

The `/leave-old-sw` option attempts to preserve the existing software image after downloading the new one.

General syntax:

```
Switch# archive download-sw /leave-old-sw /reload tftp://TFTP_SERVER_IP/IMAGE.tar
```

Example using placeholder values:

```
Switch# archive download-sw /leave-old-sw /reload tftp://192.168.99.10/new-ios-image.tar
```

Replace the server address and filename with the actual values.

The switch will:

1. Connect to the TFTP server.
    
2. Download the IOS package.
    
3. Extract the software files.
    
4. Check the image compatibility.
    
5. Configure the boot environment for the new image.
    
6. Reload the switch after a successful installation.
    

Monitor the console output until the process finishes.

**Important:**

- Do not disconnect power during the upgrade.
    
- Do not interrupt the transfer.
    
- Do not use `/overwrite` if you intend to preserve the old image.
    
- `/leave-old-sw` may fail if there is insufficient flash space.
    
- Do not use `/no-version-check` to bypass compatibility checks.
    

If the command is not available, check:

```
Switch# archive ?
Switch# archive download-sw ?
```

Do not improvise an alternative installation command without confirming the supported procedure for the exact image format.

## 9. Verify the New IOS Version

After the switch reloads, reconnect through the console.

Display the IOS version:

```
Switch# show version
```

Check the boot information:

```
Switch# show boot
```

Inspect flash:

```
Switch# dir flash:
```

Confirm:

- The expected IOS version is running.
    
- The new image is present.
    
- The boot path points to the intended image.
    
- The old image remains available if it was retained.
    

## 10. Verify Switch Operation

An IOS upgrade should not be considered complete until the switch's important functions have been tested.

### Check interfaces

```
Switch# show interfaces status
```

### Check VLANs

```
Switch# show vlan brief
```

### Check trunks

```
Switch# show interfaces trunk
```

### Check spanning tree

```
Switch# show spanning-tree
```

### Check management connectivity

```
Switch# show ip interface brief
Switch# ping 192.168.99.1
```

Replace the example gateway with the actual management gateway.

Also test SSH access and connectivity between representative devices on the network.

## 11. Troubleshooting

### TFTP Server Is Unreachable

Check:

```
Switch# ping 192.168.99.10
```

On Arch Linux:

```
ip -4 addr
ip route
```

Check the TFTP service, firewall and server directory permissions.

### Not Enough Flash Memory

Check:

```
Switch# dir flash:
```

Do not delete the working IOS image without first establishing a safe recovery path.

### Image Is Not Compatible

Verify:

- Exact switch model.
    
- IOS image platform.
    
- LAN Base feature set.
    
- Release notes.
    
- Minimum hardware requirements.
    

Do not force installation using compatibility-bypass options.

### Switch Boots into the Old Version

Check:

```
Switch# show version
Switch# show boot
Switch# dir flash:
```

Inspect the boot configuration and confirm that the new image was successfully installed.

### Switch Does Not Boot Normally

Keep console access connected and record the complete boot error.

Do not erase flash or format the filesystem. Use the Cisco recovery procedure appropriate to the boot loader and exact switch model.

If recovery is necessary, use the verified backup image and official Cisco documentation.

## 12. Rollback Considerations

If the new IOS image causes problems:

1. Keep console access.
    
2. Inspect the boot configuration.
    
3. Confirm that the old image still exists.
    
4. Confirm that the old image is valid and compatible.
    
5. Configure the boot environment to use the old image, following the supported boot procedure.
    
6. Save the configuration and reload only when the recovery path is verified.
    

For example, if the old image is still present:

```
Switch# configure terminal
Switch(config)# no boot system
Switch(config)# boot system flash:/c2960-lanbasek9-mz.152-4.E8.bin
Switch(config)# end
Switch# copy running-config startup-config
```

Verify the boot configuration before reloading:

```
Switch# show boot
```

Do not assume rollback is possible if the old image was overwritten or deleted.

## 13. Best Practices

- Use official Cisco software downloads.
    
- Read release notes before upgrading.
    
- Verify the exact hardware model.
    
- Back up the running configuration.
    
- Back up the existing IOS image.
    
- Verify image checksums.
    
- Check flash capacity before installation.
    
- Keep console access available.
    
- Avoid upgrades during business hours.
    
- Preserve the old image until the new one is tested.
    
- Never interrupt power during an upgrade.
    
- Document the old and new IOS versions.
    

## 14. Practical Pre-Upgrade Checklist

- Identify the switch model.
    
- Record the current IOS version.
    
- Record the current boot image.
    
- Read the new IOS release notes.
    
- Confirm hardware compatibility.
    
- Download the correct IOS package.
    
- Verify the image checksum.
    
- Back up the running configuration.
    
- Back up the existing IOS image.
    
- Check flash capacity.
    
- Prepare and test the TFTP server.
    
- Confirm console access.
    
- Perform the upgrade.
    
- Verify the new IOS version.
    
- Test VLANs, trunks, STP and connectivity.
    
- Document the result.
    

## Related Notes

- [[Identify Switch Model and IOS Version]]
    
- [[IOS Image and Flash Management]]
    
- [[Save and Backup Switch Configuration]]
    
- [[Backup and Restore Configuration]]
    
- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Show Commands Reference]]
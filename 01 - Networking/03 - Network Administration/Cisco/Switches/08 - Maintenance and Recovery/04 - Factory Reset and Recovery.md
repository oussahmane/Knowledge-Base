# Factory Reset and Recovery

## 1. Overview

A factory reset removes the switch's saved configuration and returns it to its default configuration.

For a Cisco Catalyst WS-C2960+48PST-L running IOS 15.2(4)E8, the reset process generally involves:

1. Backing up the current configuration.
    
2. Removing the startup configuration.
    
3. Checking and removing the VLAN database if necessary.
    
4. Reloading the switch.
    
5. Verifying the default configuration.
    

**Important:** A factory reset disrupts network connectivity and removes configuration such as VLANs, management IP addresses, passwords, trunks and interface settings.

Do not perform this procedure on a production switch without authorization and a verified backup.

## 2. Before Resetting the Switch

Connect through the console and enter privileged EXEC mode:

```
Switch> enable
```

Inspect the current configuration:

```
Switch# show running-config
Switch# show startup-config
Switch# show vlan brief
Switch# show version
Switch# dir flash:
```

Back up the configuration before resetting:

```
Switch# copy running-config startup-config
Switch# copy startup-config tftp:
```

Follow the prompts and save the backup on a separate machine.

If you need to preserve the VLAN database, record the VLAN configuration and back up `vlan.dat` if it exists.

## 3. Factory Reset Procedure

### Step 1: Erase the Startup Configuration

```
Switch# erase startup-config
```

Confirm when prompted.

This removes the saved startup configuration.

### Step 2: Check the VLAN Database

Inspect flash:

```
Switch# dir flash:
```

Look for:

```
vlan.dat
```

If the file exists and you intend to remove the VLAN database, delete it:

```
Switch# delete flash:vlan.dat
```

Confirm the deletion.

**Important:**

- Check that the file exists before deleting it.
    
- If `vlan.dat` is absent, continue without deleting anything.
    
- Do not delete IOS image files.
    
- Do not format flash memory.
    

### Step 3: Reload the Switch

```
Switch# reload
```

If asked whether to save the configuration:

```
System configuration has been modified. Save? [yes/no]:
```

For a factory reset, answer:

```
no
```

Confirm the reload if prompted.

### Step 4: Skip the Initial Configuration Dialog

After the switch restarts, you may see:

```
Would you like to enter the initial configuration dialog? [yes/no]:
```

Answer:

```
no
```

Press Enter if prompted.

## 4. Verify the Factory Reset

Enter privileged EXEC mode:

```
Switch> enable
```

Check the VLAN database:

```
Switch# show vlan brief
```

A successful reset should show VLAN 1 and the reserved default VLANs 1002–1005, unless the platform displays additional default entries.

Check the interfaces:

```
Switch# show interfaces status
```

Check the IP configuration:

```
Switch# show ip interface brief
```

Check the configuration:

```
Switch# show running-config
```

Verify that your previous hostname, management IP, VLANs, passwords and interface settings are no longer present.

## 5. Recover the Configuration from a Backup

If you have a configuration backup on a TFTP server, you can restore it.

First, verify connectivity to the server:

```
Switch# ping 192.168.99.10
```

Replace the example address with your TFTP server address.

### Restore into the Running Configuration

```
Switch# copy tftp: running-config
```

Example prompts:

```
Address or name of remote host []? 192.168.99.10
Source filename []? switch-config-backup.cfg
```

This merges the backup into the current running configuration. It does not necessarily remove settings that are absent from the backup.

Inspect the resulting configuration:

```
Switch# show running-config
```

If the restored configuration is correct, save it:

```
Switch# copy running-config startup-config
```

**Important:** A configuration restore can change management access, VLANs, interface states and network connectivity. Make sure the backup belongs to this switch and is compatible with its environment.

## 6. Recover the VLAN Database

The VLAN database may be stored separately from the startup configuration in `flash:vlan.dat`.

Check whether the file exists:

```
Switch# dir flash:
```

If you previously backed up the VLAN database, restore it using the appropriate file-copy procedure for your IOS version.

After restoring, verify:

```
Switch# show vlan brief
```

**Note:** Restoring a configuration file does not always restore the separate VLAN database. Verify both independently.

## 7. Recover Management Access

After a reset, the switch may no longer have a management IP address.

You can configure a temporary management SVI:

```
Switch# configure terminal

Switch(config)# vlan 99
Switch(config-vlan)# name NET-MGMT
Switch(config-vlan)# exit

Switch(config)# interface vlan 99
Switch(config-if)# ip address 192.168.99.2 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit

Switch(config)# ip default-gateway 192.168.99.1

Switch(config)# end
```

For the SVI to become operational, VLAN 99 must have an active member port or trunk in an appropriate forwarding state.

Verify:

```
Switch# show ip interface brief
Switch# show vlan brief
```

Save when the configuration is ready:

```
Switch# copy running-config startup-config
```

## 8. Basic IOS Boot Recovery

If the switch fails to boot normally, connect through the console and observe the complete boot output.

Do not immediately erase flash or delete files.

### Check the Boot Process

Look for messages indicating:

- IOS image not found.
    
- Invalid or corrupted image.
    
- Flash read errors.
    
- Boot variable problems.
    
- Filesystem errors.
    

### Inspect Flash from the Available Boot Environment

If the switch reaches a boot loader prompt, use its available help:

```
switch: ?
```

The available commands depend on the boot loader version.

If supported, inspect flash:

```
switch: dir flash:
```

Do not assume every IOS command is available at the boot loader prompt.

### Boot a Known Valid IOS Image

If a valid image is present, follow the boot loader's supported boot procedure for that exact image.

Do not guess the image filename or use commands from another Catalyst model.

If the image is missing or corrupted, consult the official recovery documentation for the exact hardware model before proceeding.

## 9. Password Recovery

If you have lost access to privileged EXEC mode, password recovery may be possible through the switch's boot loader.

The procedure is different from a normal factory reset.

Before attempting it:

- Confirm that you are authorized to administer the switch.
    
- Have physical console access.
    
- Identify the exact boot loader version.
    
- Consult the official password-recovery procedure for the Catalyst 2960-Plus.
    
- Understand that recovery procedures may affect the saved configuration.
    

Do not delete configuration files or modify the boot environment based on instructions for a different switch model.

## 10. Troubleshooting

### VLANs Still Exist After Reset

Check:

```
Switch# show vlan brief
Switch# dir flash:
```

The VLAN database may still exist in `flash:vlan.dat`.

Only remove that file when you intend to erase the VLAN database.

### Switch Still Has Its Old Configuration

Check:

```
Switch# show startup-config
Switch# show running-config
```

Make sure you answered `no` to the save prompt during the reset reload.

### Management SVI Is Down

Check:

```
Switch# show ip interface brief
Switch# show vlan brief
Switch# show interfaces status
```

Verify that the VLAN exists and has an active member port or trunk.

### Switch Cannot Boot IOS

Do not erase flash or format the filesystem.

Record the boot error and inspect the boot loader's available commands. Use a verified, compatible IOS image and the official recovery procedure.

## 11. Practical Factory Reset Checklist

- Confirm that resetting the switch is authorized.
    
- Back up the running configuration.
    
- Back up the IOS image if required.
    
- Record VLANs and interface assignments.
    
- Check whether `vlan.dat` exists.
    
- Erase the startup configuration.
    
- Delete `vlan.dat` only if it exists and a VLAN reset is intended.
    
- Reload the switch.
    
- Answer `no` to saving the old configuration.
    
- Skip the initial configuration dialog.
    
- Verify VLANs, interfaces and running configuration.
    
- Reconfigure management access.
    
- Restore required settings if needed.
    
- Save the new configuration.
    

## 12. Important Safety Rules

- Never format flash as a routine factory-reset step.
    
- Never delete the working IOS image.
    
- Never delete unknown system files.
    
- Keep a configuration backup outside the switch.
    
- Preserve console access during recovery.
    
- Verify the switch model before following recovery instructions.
    
- Do not interrupt power during an IOS upgrade or recovery.
    
- Do not restore an unknown configuration backup.
    

## Related Notes

- [[Reset Cisco Switch to Factory Defaults]]
    
- [[IOS Image and Flash Management]]
    
- [[Upgrade Cisco IOS]]
    
- [[Backup and Restore Configuration]]
    
- [[Save and Backup Switch Configuration]]
    
- [[Identify Switch Model and IOS Version]]
    
- [[Connect to Cisco Switch Using Arch Linux]]
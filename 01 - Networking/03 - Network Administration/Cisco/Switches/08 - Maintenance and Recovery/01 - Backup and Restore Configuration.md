# Backup and Restore Configuration

## 1. Overview

Backing up a Cisco switch configuration is essential for network administration and disaster recovery.

A configuration backup allows administrators to:

- Recover from accidental configuration changes.
    
- Restore a switch after a factory reset.
    
- Replace a faulty switch while preserving its configuration.
    
- Maintain configuration history.
    
- Recover from configuration corruption.
    

Cisco IOS maintains two important configuration files:

|Configuration|Description|
|---|---|
|Running Configuration|Active configuration currently used by the switch|
|Startup Configuration|Configuration loaded during the next boot|

## 2. Understand Running and Startup Configuration

### Running Configuration

The running configuration is stored in RAM.

Display it:

```
show running-config
```

Characteristics:

- Contains active configuration changes.
    
- Changes take effect immediately.
    
- Lost after a reload unless saved.
    

### Startup Configuration

The startup configuration is stored in nonvolatile memory.

Display it:

```
show startup-config
```

Characteristics:

- Persists after a reboot.
    
- Loaded when the switch starts.
    
- Updated when the running configuration is saved.
    

## 3. Step 1: Save the Current Configuration

After making configuration changes, save them.

```
copy running-config startup-config
```

When prompted:

```
Destination filename [startup-config]?
```

Press Enter.

Alternative command:

```
write memory
```

Verify:

```
show startup-config
```

**Important:** Saving the configuration protects your changes against a normal reboot, but it does not create an external backup.

## 4. Step 2: Check Available Flash Storage

Before creating a local backup, inspect the switch flash storage.

```
dir flash:
```

This displays files stored in flash memory.

Check available storage before copying configuration files.

**Important:** Never delete the IOS image to make space unless you have a verified replacement and a recovery plan. Your Catalyst 2960 uses its IOS image to boot.

## 5. Step 3: Back Up Configuration to a TFTP Server

TFTP (Trivial File Transfer Protocol) allows you to transfer configuration files between the switch and a network server.

### Requirements

You need:

- A reachable TFTP server.
    
- The TFTP server IP address.
    
- Network connectivity between the switch and server.
    
- Write permission on the TFTP server directory.
    

Example:

- Switch management IP: `192.168.99.2`
    
- TFTP server IP: `192.168.99.10`
    

### Back up the running configuration

```
copy running-config tftp:
```

Enter the TFTP server address:

```
Address or name of remote host []? 192.168.99.10
```

Enter the destination filename:

```
Destination filename [switch-confg]? SW1-running-config
```

### Back up the startup configuration

```
copy startup-config tftp:
```

Use a different filename:

```
Destination filename [startup-config]? SW1-startup-config
```

You now have external copies of both configurations.

## 6. Step 4: Back Up Configuration Using a TFTP Server on Linux

You can use your Arch Linux computer as a TFTP server.

Install a TFTP server package if available in your repositories:

```
sudo pacman -S tftp-hpa
```

Create a directory for TFTP files:

```
sudo mkdir -p /var/lib/tftpboot
```

Configure the TFTP service according to the installed package's systemd unit and configuration.

Check available service units:

```
systemctl list-unit-files | grep -i tftp
```

Start and enable the appropriate service.

Check its status:

```
systemctl status tftpd.service
```

The actual service name and configuration path may vary by package.

Ensure:

- The server listens on the correct network interface.
    
- The TFTP directory is writable by the service.
    
- Firewall rules permit UDP port 69 and the server's TFTP transfer traffic.
    
- The switch can reach the Linux computer.
    

Test network connectivity from the switch:

```
ping 192.168.99.10
```

Then perform the TFTP backup.

> TFTP does not provide encryption or authentication. Use it only on a trusted management network.

## 7. Step 5: Restore Configuration from TFTP

To restore a configuration file from a TFTP server into the running configuration:

```
copy tftp: running-config
```

Enter the server address:

```
Address or name of remote host []? 192.168.99.10
```

Enter the filename:

```
Source filename []? SW1-startup-config
```

The switch downloads and applies the configuration.

**Important:** Copying into `running-config` merges configuration commands with the current active configuration. It does not necessarily remove existing settings that are absent from the backup.

Review the result carefully.

### Save the restored configuration

After verification:

```
copy running-config startup-config
```

## 8. Step 6: Restore Configuration from Flash

If a backup file is stored in flash memory, inspect the directory:

```
dir flash:
```

Restore a configuration file into the running configuration:

```
copy flash:backup-config running-config
```

Replace `backup-config` with the actual filename.

Verify:

```
show running-config
```

Save if the configuration is correct:

```
copy running-config startup-config
```

## 9. Step 7: Replace the Startup Configuration

If you need to replace the saved startup configuration with a verified configuration file, first understand the recovery procedure and ensure that you have console access.

One possible method is to load the desired configuration into the running configuration and then save it:

```
copy tftp: running-config
copy running-config startup-config
```

Remember that the first operation merges configuration commands. It is not a guaranteed exact replacement.

For a clean recovery, use a controlled procedure appropriate to the switch and backup file, and verify the resulting configuration before saving.

## 10. Step 8: Verify the Backup and Restoration

After backing up:

```
show running-config
show startup-config
dir flash:
```

After restoring:

```
show running-config
show startup-config
show ip interface brief
show vlan brief
show interfaces trunk
show spanning-tree
```

Verify important settings:

- Hostname.
    
- Enable secret.
    
- Local user accounts.
    
- Management IP address.
    
- Default gateway.
    
- VLAN database.
    
- Access port assignments.
    
- Trunk configuration.
    
- Spanning Tree configuration.
    
- Port Security.
    
- SSH configuration.
    

**Important:** VLAN information may be stored separately in `vlan.dat`. A running-config or startup-config backup alone may not preserve the complete VLAN database.

Check flash:

```
dir flash:
```

If `vlan.dat` exists, include it in your backup and recovery plan.

## 11. Configuration Backup and VLAN Database

Cisco switches can store VLAN information separately from the startup configuration.

Check for the VLAN database file:

```
dir flash:
```

Look for:

```
vlan.dat
```

If supported, copy it to a TFTP server:

```
copy flash:vlan.dat tftp:
```

Provide the server IP and destination filename when prompted.

For recovery, follow the platform-specific VLAN database restoration procedure. Avoid overwriting the active VLAN database while the switch is operating without understanding the impact.

**Important:** Your previous factory-reset inspection showed that `vlan.dat` was absent at that time. Check whether it exists before attempting to back it up.

## 12. Common Backup and Restore Problems

|Problem|Possible cause|Solution|
|---|---|---|
|TFTP transfer fails|Server unreachable|Test connectivity with `ping`|
|Permission denied|TFTP directory is not writable|Correct server permissions|
|File not found|Incorrect filename|Verify the backup filename|
|Not enough flash space|Insufficient storage|Inspect `dir flash:`|
|Restored settings are incomplete|Configuration merge behavior|Review and reconcile existing settings|
|VLANs are missing|VLAN database was not backed up|Check for and back up `vlan.dat`|
|Configuration changes disappear after reboot|Configuration was not saved|Save with `copy running-config startup-config`|

## 13. Complete Backup and Restore Command Reference

### Save configuration

```
copy running-config startup-config
write memory
```

### Display configuration

```
show running-config
show startup-config
```

### Inspect flash

```
dir flash:
```

### Back up to TFTP

```
copy running-config tftp:
copy startup-config tftp:
```

### Restore from TFTP

```
copy tftp: running-config
```

### Restore from flash

```
copy flash:backup-config running-config
```

### Back up VLAN database if present

```
copy flash:vlan.dat tftp:
```

## 14. Best Practices

- Save the configuration after every successful change.
    
- Maintain external configuration backups.
    
- Back up both running and startup configurations when appropriate.
    
- Include the VLAN database in the recovery plan.
    
- Use descriptive filenames containing the switch name and date.
    
- Keep backups in a secure location.
    
- Test restoration procedures in a lab.
    
- Keep a copy of the correct IOS image separately.
    
- Maintain console access during recovery.
    
- Never delete the IOS image as part of routine configuration backup.
    

## 15. Lab Exercise

### Objective

Back up and restore your Catalyst 2960 configuration using a TFTP server.

### Tasks

1. Save the current configuration.
    
2. Inspect the flash directory.
    
3. Set up a TFTP server on your Linux computer.
    
4. Verify connectivity between the switch and TFTP server.
    
5. Back up the running configuration.
    
6. Back up the startup configuration.
    
7. Verify that both files exist on the server.
    
8. Make a harmless configuration change.
    
9. Restore the original configuration into the running configuration.
    
10. Inspect the resulting configuration.
    
11. Save only after confirming the result.
    

### Useful commands

```
show running-config
show startup-config
dir flash:
ping 192.168.99.10

copy running-config tftp:
copy startup-config tftp:
copy tftp: running-config

show vlan brief
show ip interface brief
```

### Expected result

You should have external configuration backups and be able to restore the required settings without losing the switch's IOS image.

## Related Notes

- [[Save and Backup Switch Configuration]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Create and Name VLANs]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Configure SSH Access]]
    
- [[Show Commands Reference]]
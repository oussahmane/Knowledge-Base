# Save and Backup Switch Configuration

## 1. Objective

Learn how to save, back up, export and restore Cisco switch configurations.

Cisco IOS maintains two main configurations:

- **Running Configuration:** The active configuration stored in RAM.
    
- **Startup Configuration:** The saved configuration stored in NVRAM and loaded during boot.
    

**Important:** Changes made to the running configuration are not automatically saved. If the switch restarts before saving, unsaved changes may be lost.

## 2. Requirements

- Cisco switch (e.g. WS-C2960+48PST-L)
    
- Console or SSH access
    
- Privileged EXEC mode access
    
- TFTP server or another supported backup method for external backups
    

Related note: [[Connect to Cisco Switch Using Arch Linux]]

## 3. Understand Cisco Configuration Storage

|Configuration|Storage|Purpose|
|---|---|---|
|Running-config|RAM|Current active configuration|
|Startup-config|NVRAM|Configuration loaded during boot|

## 4. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 5. View Current Configuration

Display the active configuration:

```
Switch# show running-config
```

Display the saved configuration:

```
Switch# show startup-config
```

Compare both configurations to identify changes that have not been saved.

## 6. Save Running Configuration

Save the current configuration to startup configuration:

```
Switch# copy running-config startup-config
```

When prompted:

```
Destination filename [startup-config]?
```

Press Enter.

Expected output:

```
Building configuration...
[OK]
```

Alternative command:

```
Switch# write memory
```

Both commands save the running configuration for the next reboot.

## 7. Backup Configuration to a TFTP Server

TFTP allows you to transfer configuration files from the switch to an external server.

### Step 1: Prepare the TFTP Server

- Start a TFTP server on your computer or another network device.
    
- Ensure the switch can reach the TFTP server.
    
- Identify the TFTP server IP address.
    

Example:

```
TFTP Server: 192.168.99.10
Switch Management IP: 192.168.99.2
```

### Step 2: Copy Running Configuration to TFTP

```
Switch# copy running-config tftp:
```

When prompted:

```
Address or name of remote host []?
```

Enter:

```
192.168.99.10
```

Then enter the destination filename:

```
Destination filename [switch-confg]?
```

Example:

```
SW1-running-config.cfg
```

### Step 3: Copy Startup Configuration to TFTP

```
Switch# copy startup-config tftp:
```

Enter the TFTP server IP and destination filename when prompted.

Example:

```
SW1-startup-config.cfg
```

## 8. Restore Configuration from TFTP

To restore a running configuration from a TFTP server:

```
Switch# copy tftp: running-config
```

Enter the TFTP server IP and filename when prompted.

To restore the startup configuration:

```
Switch# copy tftp: startup-config
```

**Important:** Copying into `running-config` merges the downloaded configuration with the existing active configuration. It does not necessarily replace every existing setting.

Restoring to `startup-config` changes the saved configuration used at the next boot.

## 9. Verify Configuration Backup

Check the active configuration:

```
Switch# show running-config
```

Check the saved configuration:

```
Switch# show startup-config
```

Check flash filesystem contents:

```
Switch# dir flash:
```

For an external TFTP backup, verify that the destination file exists on the TFTP server.

## 10. Important Commands Reference

|Command|Purpose|
|---|---|
|`show running-config`|Display active configuration|
|`show startup-config`|Display saved configuration|
|`copy running-config startup-config`|Save active configuration|
|`write memory`|Alternative save command|
|`copy running-config tftp:`|Back up active configuration to TFTP|
|`copy startup-config tftp:`|Back up saved configuration to TFTP|
|`copy tftp: running-config`|Restore into active configuration|
|`copy tftp: startup-config`|Restore saved configuration|
|`dir flash:`|Display flash filesystem contents|
|`show version`|Display switch information|

## 11. Troubleshooting

### TFTP Transfer Fails

Check:

- TFTP server is running.
    
- Correct server IP address.
    
- Switch management interface is operational.
    
- VLAN connectivity is correct.
    
- Network routing and firewall rules allow TFTP traffic.
    

### Configuration Changes Disappear After Reboot

Possible cause: Changes were made to running-config but were never saved.

Solution:

```
Switch# copy running-config startup-config
```

### Startup Configuration Does Not Match Running Configuration

Compare:

```
Switch# show running-config
Switch# show startup-config
```

Save the current configuration if the changes are intended to persist.

## 12. Best Practices

- Save configuration after every successful configuration task.
    
- Back up configurations before major network changes.
    
- Keep external backups in a secure location.
    
- Use descriptive filenames containing the switch hostname and backup date.
    
- Never share configuration backups publicly without checking for passwords, IP addresses and other sensitive information.
    
- Keep backups of both running and startup configurations when appropriate.
    

## 13. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Configure Hostname]]
    
- [[Configure Enable Secret and Console Password]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Identify Switch Model and IOS Version]]
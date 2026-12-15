# Configure Hostname

## 1. Objective

Configure a unique hostname for a Cisco switch to make it easier to identify and manage network devices.

The default Cisco switch hostname is usually:

```
Switch
```

Example hostname:

```
SW1
```

## 2. Requirements

- Cisco switch (e.g. WS-C2960+48PST-L)
    
- Console connection or SSH access
    
- Privileged EXEC mode access
    

Related note: [[Connect to Cisco Switch Using Arch Linux]]

## 3. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 4. Enter Global Configuration Mode

```
Switch# configure terminal
Switch(config)#
```

## 5. Configure the Hostname

Use the `hostname` command followed by the desired device name.

```
Switch(config)# hostname SW1
SW1(config)#
```

The command prompt changes immediately to reflect the new hostname.

## 6. Exit Configuration Mode

```
SW1(config)# end
SW1#
```

## 7. Verify Hostname

Display the running configuration:

```
SW1# show running-config
```

Look for:

```
hostname SW1
```

You can also use:

```
SW1# show version
```

The hostname is displayed in the device information.

## 8. Save Configuration

Save the hostname so it persists after reboot:

```
SW1# copy running-config startup-config
```

Press Enter if prompted to confirm the destination filename.

Alternative:

```
SW1# write memory
```

## 9. Rename the Switch Again

To change the hostname:

```
SW1# configure terminal
SW1(config)# hostname SW2
SW2(config)# end
SW2# copy running-config startup-config
```

## 10. Important Commands Reference

|Command|Purpose|
|---|---|
|`enable`|Enter privileged EXEC mode|
|`configure terminal`|Enter global configuration mode|
|`hostname SW1`|Configure switch hostname|
|`end`|Exit configuration mode|
|`show running-config`|Verify active configuration|
|`show version`|Display device information|
|`copy running-config startup-config`|Save configuration|
|`write memory`|Alternative save command|

## 11. Example Naming Convention

For a network containing multiple switches:

|Device|Hostname|
|---|---|
|First Floor Switch|SW1|
|Second Floor Switch|SW2|
|Server Room Switch|SW-SERVER|
|Core Switch|SW-CORE|
|Access Switch|SW-ACCESS|

Use consistent hostnames to simplify network administration and troubleshooting.

## 12. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Identify Switch Model and IOS Version]]
    
- [[Configure Enable Secret]]
    
- [[Configure Management IP Address]]
    
- [[Save and Backup Switch Configuration]]
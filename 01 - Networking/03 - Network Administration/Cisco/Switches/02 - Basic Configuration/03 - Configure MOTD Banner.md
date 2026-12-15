# Configure MOTD Banner

## 1. Objective

Configure a Message of the Day (MOTD) banner to display a warning or informational message whenever someone connects to the Cisco switch through the console or a remote terminal session.

MOTD banners are commonly used to warn unauthorized users that access to the device is restricted.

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

## 5. Configure the MOTD Banner

Use the `banner motd` command followed by a delimiter character.

Syntax:

```
Switch(config)# banner motd <delimiter> MESSAGE <delimiter>
```

Example:

```
Switch(config)# banner motd #
Unauthorized access is prohibited!
#
```

The `#` character marks the beginning and end of the banner message. You can use another delimiter as long as it does not appear in the message.

## 6. Configure a Multiline Banner

You can display a message across multiple lines:

```
Switch(config)# banner motd #
****************************************
*          AUTHORIZED ACCESS ONLY       *
*     Unauthorized access prohibited   *
****************************************
#
```

## 7. Exit Configuration Mode

```
Switch(config)# end
Switch#
```

## 8. Verify the Configuration

Display the running configuration:

```
Switch# show running-config
```

Look for:

```
banner motd ^C
Unauthorized access is prohibited!
^C
```

The displayed delimiter may differ depending on the character you selected.

## 9. Save Configuration

Save the banner so it remains configured after reboot:

```
Switch# copy running-config startup-config
```

Press Enter if prompted to confirm the destination filename.

Alternative:

```
Switch# write memory
```

## 10. Test the MOTD Banner

Disconnect and reconnect to the switch console, or establish a new SSH session after configuring SSH.

The banner should appear before the login prompt.

Example:

```
Unauthorized access is prohibited!

Switch>
```

## 11. Remove the MOTD Banner

To remove the configured banner:

```
Switch# configure terminal
Switch(config)# no banner motd
Switch(config)# end
```

Save the change:

```
Switch# copy running-config startup-config
```

## 12. Important Commands Reference

|Command|Purpose|
|---|---|
|`enable`|Enter privileged EXEC mode|
|`configure terminal`|Enter global configuration mode|
|`banner motd # MESSAGE #`|Configure MOTD banner|
|`show running-config`|Verify banner configuration|
|`no banner motd`|Remove MOTD banner|
|`end`|Exit configuration mode|
|`copy running-config startup-config`|Save configuration|
|`write memory`|Alternative save command|

## 13. Security Notes

- Use a clear warning message to indicate that access is restricted.
    
- Avoid displaying sensitive network information in banners.
    
- Do not treat an MOTD banner as an authentication or security mechanism.
    
- Use appropriate legal wording for your organization and environment.
    

## 14. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Configure Hostname]]
    
- [[Configure Enable Secret and Console Password]]
    
- [[Configure SSH Access]]
    
- [[Secure Console and VTY Access]]
    
- [[Save and Backup Switch Configuration]]
# Configure Enable Secret and Console Password

## 1. Objective

Configure password protection for:

- **Privileged EXEC mode:** Protect access to administrative commands using `enable secret`.
    
- **Console access:** Require authentication when connecting physically through the console port.
    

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

## 5. Configure Enable Secret

Set a password required to enter privileged EXEC mode:

```
Switch(config)# enable secret YOUR_PASSWORD
```

Example:

```
Switch(config)# enable secret MySecurePassword123
```

The `enable secret` command stores the password in encrypted form in the switch configuration.

## 6. Configure Console Password

Enter console line configuration mode:

```
Switch(config)# line console 0
Switch(config-line)#
```

Set the console password:

```
Switch(config-line)# password YOUR_PASSWORD
```

Enable password authentication:

```
Switch(config-line)# login
```

Exit console configuration mode:

```
Switch(config-line)# exit
```

## 7. Exit Configuration Mode

```
Switch(config)# end
Switch#
```

## 8. Save Configuration

Save the configuration so the passwords remain after reboot:

```
Switch# copy running-config startup-config
```

Press Enter if prompted to confirm the destination filename.

Alternative:

```
Switch# write memory
```

## 9. Verify Configuration

Display the running configuration:

```
Switch# show running-config
```

Look for:

```
enable secret <encrypted-password>
!
line con 0
 password <encrypted-password>
 login
```

The actual password representation depends on the IOS password encryption settings.

## 10. Test Authentication

### Test Enable Secret

1. Exit privileged EXEC mode:
    

```
Switch# disable
Switch>
```

2. Enter privileged mode again:
    

```
Switch> enable
Password:
```

3. Enter your enable secret.
    

Expected result:

```
Switch#
```

### Test Console Password

1. Exit the current console session.
    
2. Disconnect and reconnect to the console, or start a fresh console session.
    
3. The switch should request the console password before providing CLI access.
    

**Important:** Do not close your existing administrative session until you have verified that the new credentials work.

## 11. Important Commands Reference

|Command|Purpose|
|---|---|
|`enable`|Enter privileged EXEC mode|
|`configure terminal`|Enter global configuration mode|
|`enable secret PASSWORD`|Configure privileged EXEC password|
|`line console 0`|Enter console line configuration|
|`password PASSWORD`|Set console password|
|`login`|Enable console password authentication|
|`exit`|Exit current configuration mode|
|`end`|Return to privileged EXEC mode|
|`show running-config`|Verify active configuration|
|`copy running-config startup-config`|Save configuration|
|`disable`|Return to user EXEC mode|

## 12. Security Notes

- Prefer `enable secret` over the older `enable password` command.
    
- Use strong, unique passwords.
    
- Never share passwords in documentation or GitHub repositories.
    
- Do not assume console authentication protects SSH or Telnet access; configure VTY authentication separately.
    
- Avoid enabling Telnet because it transmits credentials without encryption.
    

## 13. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Configure Hostname]]
    
- [[Configure SSH Access]]
    
- [[Secure Console and VTY Access]]
    
- [[Save and Backup Switch Configuration]]
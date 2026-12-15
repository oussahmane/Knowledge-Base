# Secure Console and VTY Access

## 1. Overview

Cisco switches provide two main types of command-line access:

- **Console access:** Physical access through the console port.
    
- **VTY access:** Remote access through Telnet or SSH.
    

Securing both access methods helps prevent unauthorized users from configuring or accessing the switch.

**Security recommendations:**

- Use strong passwords.
    
- Protect privileged EXEC mode with `enable secret`.
    
- Prefer SSH over Telnet.
    
- Use local user accounts for authentication.
    
- Restrict remote access to SSH only.
    
- Encrypt passwords in the configuration where supported.
    

## 2. Secure Console Access

Console access is used for local switch administration.

Enter global configuration mode:

```
enable
configure terminal
```

Configure the console line:

```
line console 0
password CONSOLE_PASSWORD
login
exec-timeout 5 0
logging synchronous
exit
```

### Command explanation

|Command|Purpose|
|---|---|
|`line console 0`|Enters console line configuration|
|`password`|Sets the console password|
|`login`|Requires password authentication|
|`exec-timeout 5 0`|Disconnects idle sessions after 5 minutes|
|`logging synchronous`|Prevents log messages from interrupting commands|

> Replace `CONSOLE_PASSWORD` with a strong password.

## 3. Create a Local User Account

Create a local administrator account:

```
username admin privilege 15 secret STRONG_PASSWORD
```

- `username admin`: Creates a user named admin.
    
- `privilege 15`: Assigns the highest privilege level.
    
- `secret`: Stores a hashed password rather than a plain-text password.
    

Use a unique, strong password.

## 4. Secure VTY Access with SSH

VTY lines provide remote CLI access.

### Step 1: Configure the hostname

SSH requires a hostname:

```
hostname SW1
```

### Step 2: Configure the domain name

```
ip domain-name lab.local
```

### Step 3: Create an RSA key pair

```
crypto key generate rsa
```

When prompted for the modulus size, enter:

```
2048
```

The switch uses these keys to establish SSH connections.

### Step 4: Configure SSH version 2

```
ip ssh version 2
```

### Step 5: Configure VTY authentication

```
line vty 0 15
login local
transport input ssh
exec-timeout 5 0
exit
```

### Command explanation

|Command|Purpose|
|---|---|
|`line vty 0 15`|Configures the available VTY lines|
|`login local`|Authenticates users using the local username database|
|`transport input ssh`|Allows SSH and blocks Telnet|
|`exec-timeout 5 0`|Disconnects idle remote sessions after 5 minutes|

**Important:** Some switch configurations or IOS versions may expose fewer VTY lines. Check the available lines with:

```
line vty ?
```

## 5. Enable Password Encryption

Use the following command:

```
service password-encryption
```

This obfuscates supported plain-text passwords in the running configuration.

> This is not strong cryptographic protection. Prefer `secret` credentials and protect configuration backups.

## 6. Verify the Configuration

### Check local users and password configuration

```
show running-config
```

### Check SSH status

```
show ip ssh
```

### Check VTY configuration

```
show running-config | section line vty
```

### Check console configuration

```
show running-config | section line con
```

### Check active sessions

```
show users
```

## 7. Test SSH Access from Linux

First, identify the switch management IP address:

```
show ip interface brief
```

From Arch Linux, connect using:

```
ssh admin@192.168.99.2
```

Replace the IP address with your switch's actual management IP.

If SSH is unavailable, verify:

- The management SVI is up.
    
- The switch has a reachable IP address.
    
- The PC and switch have network connectivity.
    
- RSA keys have been generated.
    
- SSH version 2 is enabled.
    
- VTY lines allow SSH.
    

## 8. Save the Configuration

After verifying access:

```
copy running-config startup-config
```

Or:

```
write memory
```

## 9. Troubleshooting

|Problem|Possible solution|
|---|---|
|SSH connection refused|Check SSH configuration and VTY transport settings|
|SSH authentication fails|Verify the username and password|
|SSH connection times out|Check management IP, VLAN, gateway, and connectivity|
|RSA keys missing|Generate RSA keys|
|Telnet still works|Check that VTY lines use `transport input ssh`|
|Console does not request a password|Verify `login` is configured under `line console 0`|

## 10. Complete Configuration Example

This example combines console security, local authentication, and SSH-only remote access.

```
enable
configure terminal

! Device identity
hostname SW1
ip domain-name lab.local

! Enable secret
enable secret ENABLE_SECRET

! Local administrator
username admin privilege 15 secret ADMIN_PASSWORD

! Console security
line console 0
password CONSOLE_PASSWORD
login
exec-timeout 5 0
logging synchronous
exit

! Generate RSA keys separately if prompted
crypto key generate rsa

! SSH security
ip ssh version 2

line vty 0 15
login local
transport input ssh
exec-timeout 5 0
exit

! Obfuscate supported plain-text passwords
service password-encryption

! Save configuration
end
copy running-config startup-config
```

**Security note:** Do not disconnect your current console session until you have successfully tested SSH access. Keep console access available as a recovery method.

## Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Configure Enable Secret and Console Password]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Save and Backup Switch Configuration]]
    
- [[Enable and Disable Switch Ports]]
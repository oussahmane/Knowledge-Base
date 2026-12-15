# Configure SSH Access

## 1. Overview

SSH (Secure Shell) provides encrypted remote access to a Cisco switch through the command-line interface.

Unlike Telnet, SSH encrypts communication between the administrator and the switch, protecting login credentials and transmitted data.

**SSH benefits:**

- Encrypted remote administration.
    
- Secure username and password authentication.
    
- Protection against credentials being transmitted in clear text.
    
- Remote management from Linux, Windows, or other SSH clients.
    

> Use SSH instead of Telnet whenever possible.

## 2. SSH Requirements

Before configuring SSH, ensure that the switch has:

- A hostname.
    
- An IP domain name.
    
- A management IP address.
    
- A reachable management network.
    
- A local user account.
    
- An RSA key pair.
    

## 3. Configure SSH Step by Step

### Step 1: Enter configuration mode

```
enable
configure terminal
```

### Step 2: Configure the hostname

```
hostname SW1
```

### Step 3: Configure the domain name

```
ip domain-name lab.local
```

The hostname and domain name are used when generating the RSA keys.

### Step 4: Create a local administrator account

```
username admin privilege 15 secret STRONG_PASSWORD
```

- `username admin`: Creates a local account.
    
- `privilege 15`: Assigns full administrative privilege.
    
- `secret`: Stores a hashed password.
    

### Step 5: Generate RSA keys

```
crypto key generate rsa
```

When prompted for the modulus size, enter:

```
2048
```

RSA keys are required for the SSH server.

If the command is unavailable or the switch rejects the key size, check the platform's supported options using:

```
crypto key generate rsa ?
```

### Step 6: Enable SSH version 2

```
ip ssh version 2
```

SSH version 2 provides stronger security than the older SSH version 1.

### Step 7: Configure VTY lines

```
line vty 0 15
login local
transport input ssh
exec-timeout 5 0
exit
```

|Command|Purpose|
|---|---|
|`line vty 0 15`|Enters VTY line configuration|
|`login local`|Uses the local username database|
|`transport input ssh`|Allows SSH and disables Telnet|
|`exec-timeout 5 0`|Disconnects idle sessions after 5 minutes|

Check the available VTY lines if necessary:

```
line vty ?
```

### Step 8: Save the configuration

```
end
copy running-config startup-config
```

## 4. Configure the Management IP Address

SSH requires a reachable IP address on the switch.

For example, using VLAN 99:

```
configure terminal

interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.99.1

end
```

**Important:**

- VLAN 99 must exist.
    
- At least one active switch port in VLAN 99, or an active trunk carrying VLAN 99, must be available for the SVI to come up.
    
- The management PC must have network connectivity to the switch.
    
- The default gateway is needed when managing the switch from another IP network.
    

See [[Configure Management IP Address]] and [[Configure Default Gateway]].

## 5. Verify SSH Configuration

### Check SSH status

```
show ip ssh
```

Expected information includes:

```
SSH Enabled - version 2.0
```

### Check RSA keys

```
show crypto key mypubkey rsa
```

### Check VTY configuration

```
show running-config | section line vty
```

Expected configuration:

```
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
```

### Check management interface

```
show ip interface brief
```

### Check active users

```
show users
```

## 6. Connect to the Switch from Arch Linux

From your Linux terminal, use:

```
ssh admin@192.168.99.2
```

Replace the IP address with your switch's actual management IP.

On the first connection, SSH may ask you to verify the host fingerprint. Confirm it only if you trust that you are connecting to the correct switch.

Enter the local administrator password when prompted.

To disconnect:

```
exit
```

## 7. Test SSH from Another Computer

From another computer on the same management network:

```
ssh admin@192.168.99.2
```

If the connection succeeds, remote SSH administration is working.

## 8. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Connection timed out|Network connectivity problem|Check IP, VLAN, routing, and gateway|
|Connection refused|SSH service or VTY configuration problem|Check SSH status and VTY settings|
|Authentication failed|Incorrect credentials|Verify local username and password|
|SSH version mismatch|Client and server compatibility|Verify SSH version and supported algorithms|
|RSA keys not found|Keys were not generated|Generate RSA keys|
|Management SVI down|VLAN or port is inactive|Check VLAN membership and interface status|

Useful commands:

```
show ip ssh
show running-config
show ip interface brief
show vlan brief
show interfaces status
show users
```

## 9. Disable Telnet and Allow SSH Only

To ensure that VTY lines accept only SSH connections:

```
configure terminal
line vty 0 15
transport input ssh
end
```

Verify:

```
show running-config | section line vty
```

## 10. Complete SSH Configuration Example

This example combines the essential SSH configuration for a Cisco Catalyst 2960 switch.

```
enable
configure terminal

! Switch identity
hostname SW1
ip domain-name lab.local

! Local administrator
username admin privilege 15 secret STRONG_PASSWORD

! Management interface
interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit

! Default gateway
ip default-gateway 192.168.99.1

! Generate RSA keys
crypto key generate rsa

! Enable SSH version 2
ip ssh version 2

! Secure remote access
line vty 0 15
login local
transport input ssh
exec-timeout 5 0
exit

! Save configuration
end
copy running-config startup-config
```

## 11. Security Best Practices

- Use SSH version 2.
    
- Use strong, unique passwords.
    
- Prefer local `secret` credentials over plain-text passwords.
    
- Disable Telnet on VTY lines.
    
- Set an appropriate idle session timeout.
    
- Restrict management access to trusted networks.
    
- Keep configuration backups secure.
    
- Test SSH before closing the console session.
    

## Related Notes

- [[Secure Console and VTY Access]]
    
- [[Configure Enable Secret and Console Password]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Save and Backup Switch Configuration]]
    
- [[Cisco Switch Initial Setup]]
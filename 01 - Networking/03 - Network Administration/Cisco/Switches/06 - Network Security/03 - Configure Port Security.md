# Configure Port Security

## 1. Overview

Port Security is a Cisco switch feature that controls which devices can connect to a switch port by limiting the MAC addresses allowed on that port.

It helps prevent unauthorized devices from accessing the network through unused or unauthorized switch ports.

**Main features:**

- Limit the number of MAC addresses allowed on a port.
    
- Configure allowed MAC addresses manually.
    
- Learn MAC addresses dynamically using sticky learning.
    
- Define actions when a security violation occurs.
    
- Monitor port security status and violations.
    

> Port Security is normally configured on access ports, not trunk ports.

## 2. Port Security Requirements

Before enabling Port Security:

- Configure the interface as an access port.
    
- Assign the port to the correct VLAN.
    
- Ensure the port is not configured as a trunk.
    
- Decide how many MAC addresses are allowed.
    
- Choose the violation action.
    

## 3. Enable Port Security on an Access Port

Example: Configure FastEthernet0/1 as an access port in VLAN 20.

```
enable
configure terminal

interface fastEthernet 0/1
switchport mode access
switchport access vlan 20
switchport port-security
exit
```

The command `switchport port-security` enables Port Security on the interface.

## 4. Configure the Maximum Number of MAC Addresses

By default, Port Security allows one secure MAC address per port.

To allow a maximum of two devices:

```
interface fastEthernet 0/1
switchport port-security maximum 2
```

This permits up to two secure MAC addresses on the interface.

## 5. Configure Static MAC Addresses

A static secure MAC address is manually configured by the administrator.

Example:

```
interface fastEthernet 0/1
switchport port-security mac-address 0011.2233.4455
```

Replace the example MAC address with the actual device MAC address.

To display the MAC address table:

```
show mac address-table
```

Static secure addresses remain configured until manually removed or the configuration is changed.

## 6. Configure Sticky MAC Addresses

Sticky learning allows the switch to dynamically learn MAC addresses and add them to the running configuration as secure addresses.

Example:

```
interface fastEthernet 0/1
switchport port-security mac-address sticky
```

To allow two devices:

```
interface fastEthernet 0/1
switchport port-security maximum 2
switchport port-security mac-address sticky
```

Once learned, sticky addresses appear in the running configuration.

To make them persistent after a reload, save the configuration:

```
copy running-config startup-config
```

## 7. Configure Violation Actions

A violation occurs when an unauthorized MAC address attempts to access a secured port.

Cisco supports three main violation modes.

### Protect

```
switchport port-security violation protect
```

- Drops traffic from unauthorized MAC addresses.
    
- Does not send a notification.
    
- Does not increment the security violation counter.
    

### Restrict

```
switchport port-security violation restrict
```

- Drops traffic from unauthorized MAC addresses.
    
- Increments the security violation counter.
    
- Generates notifications when configured.
    

### Shutdown

```
switchport port-security violation shutdown
```

- Places the interface into the err-disabled state.
    
- Blocks traffic on the interface.
    
- Generates a security violation notification.
    

**Comparison:**

|Mode|Drops unauthorized traffic|Increments violation counter|Disables port|
|---|---|---|---|
|Protect|Yes|No|No|
|Restrict|Yes|Yes|No|
|Shutdown|Yes|Yes|Yes|

The default violation mode is `shutdown`.

## 8. Complete Port Security Configuration Example

This example configures Fa0/1 with:

- Access VLAN 20.
    
- Maximum of two MAC addresses.
    
- Sticky MAC learning.
    
- Restrict violation mode.
    

```
enable
configure terminal

interface fastEthernet 0/1
description SECURED-ADMIN-PORT
switchport mode access
switchport access vlan 20
switchport port-security
switchport port-security maximum 2
switchport port-security mac-address sticky
switchport port-security violation restrict
no shutdown
exit

end
copy running-config startup-config
```

## 9. Verify Port Security

### Check all secure interfaces

```
show port-security
```

### Check a specific interface

```
show port-security interface fastEthernet 0/1
```

### Check learned secure MAC addresses

```
show port-security address
```

### Check the interface status

```
show interfaces status
```

### Check the running configuration

```
show running-config interface fastEthernet 0/1
```

Look for:

- Port Security enabled.
    
- Maximum MAC addresses.
    
- Current secure MAC addresses.
    
- Violation mode.
    
- Security violation count.
    

## 10. Recover an Err-Disabled Port

When the violation mode is `shutdown`, an unauthorized MAC address can place the port into an err-disabled state.

Check the interface:

```
show interfaces status
```

Check security details:

```
show port-security interface fastEthernet 0/1
```

After identifying and resolving the cause, manually recover the port:

```
configure terminal
interface fastEthernet 0/1
shutdown
no shutdown
end
```

> If the unauthorized device is still connected, the port may immediately enter the err-disabled state again.

## 11. Disable Port Security

To remove Port Security from an interface:

```
configure terminal
interface fastEthernet 0/1
no switchport port-security
end
```

To remove sticky MAC learning:

```
configure terminal
interface fastEthernet 0/1
no switchport port-security mac-address sticky
end
```

## 12. Apply Port Security to Multiple Ports

Example: Secure the ADMIN department ports from Fa0/1 to Fa0/12.

```
configure terminal

interface range fastEthernet 0/1 - 12
switchport mode access
switchport access vlan 20
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

end
copy running-config startup-config
```

**Important:** Only apply this configuration after confirming that all selected ports are access ports and that the connected devices are authorized.

## 13. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Port Security command rejected|Interface is configured as a trunk|Configure it as an access port|
|Port enters err-disabled state|Security violation|Identify unauthorized MAC address and recover the port|
|Authorized device cannot connect|Maximum MAC limit reached|Verify learned addresses and maximum limit|
|Sticky MAC not retained after reboot|Configuration was not saved|Save running configuration|
|MAC address changes unexpectedly|Different device connected|Verify the connected device and security policy|

Useful commands:

```
show port-security
show port-security interface fastEthernet 0/1
show port-security address
show mac address-table
show interfaces status
show running-config
```

## 14. Best Practices

- Enable Port Security on user-facing access ports.
    
- Use sticky learning when automatic MAC learning is appropriate.
    
- Set a maximum MAC address limit based on the number of authorized devices.
    
- Use `restrict` when you want violations logged without disabling the port.
    
- Use `shutdown` when stronger enforcement is required.
    
- Document authorized devices and their MAC addresses.
    
- Disable unused ports separately.
    
- Save the configuration after successful testing.
    

## Related Notes

- [[Assign Access Ports to VLANs]]
    
- [[Configure VLANs]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Interface Status and Statistics]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Secure Console and VTY Access]]
    
- [[Save and Backup Switch Configuration]]
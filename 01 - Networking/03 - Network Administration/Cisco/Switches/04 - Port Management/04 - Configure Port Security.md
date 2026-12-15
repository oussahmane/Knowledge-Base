# Configure Port Security

## 1. Objective

Learn how to configure **Port Security** on a Cisco Catalyst switch to control which devices can connect to a switch port.

Port Security is a Layer 2 security feature that restricts incoming traffic based on the source MAC addresses of connected devices.

It helps prevent unauthorized devices from accessing the network through physical switch ports.

## 2. How Port Security Works

Port Security allows an administrator to define:

- Maximum number of MAC addresses permitted on a port.
    
- Which MAC addresses are allowed.
    
- What happens when an unauthorized MAC address is detected.
    

Example:

If Fa0/1 is configured to allow only one MAC address, connecting another device may trigger a security violation.

## 3. Port Security Requirements

On a Cisco Catalyst 2960, Port Security is normally configured on an access port.

Before enabling Port Security, configure the interface as an access port:

```
enable
configure terminal
interface fastEthernet 0/1
switchport mode access
```

Enable Port Security:

```
switchport port-security
```

## 4. Configure Maximum MAC Addresses

By default, the maximum number of secure MAC addresses is one.

To explicitly configure a maximum of one MAC address:

```
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
end
```

To allow up to three MAC addresses:

```
configure terminal
interface fastEthernet 0/1
switchport port-security maximum 3
end
```

**Note:** The maximum applies to the total number of secure MAC addresses permitted on the interface.

## 5. Configure Sticky MAC Address Learning

Sticky learning allows the switch to dynamically learn MAC addresses and add them to the running configuration as secure sticky addresses.

Example:

```
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security mac-address sticky
end
```

Check the learned address:

```
show port-security address
```

Check the interface configuration:

```
show running-config interface fastEthernet 0/1
```

Example configuration:

```
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
```

After a MAC address is learned, a sticky MAC entry should appear in the running configuration.

Save the configuration to preserve it across a reload:

```
copy running-config startup-config
```

## 6. Configure a Static Secure MAC Address

You can manually specify which MAC address is permitted on a port.

Example:

```
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security mac-address 0011.2233.4455
end
```

Replace `0011.2233.4455` with the actual MAC address of the authorized device.

Verify:

```
show port-security address
```

## 7. Configure Port Security Violation Modes

A violation occurs when an interface receives traffic from a MAC address that exceeds the configured security policy.

Cisco provides three main violation modes.

|Mode|Behavior|
|---|---|
|protect|Drops unauthorized traffic without sending a notification|
|restrict|Drops unauthorized traffic and increments violation counters; can generate notifications|
|shutdown|Places the interface into an error-disabled state|

### 7.1 Protect Mode

```
configure terminal
interface fastEthernet 0/1
switchport port-security violation protect
end
```

### 7.2 Restrict Mode

```
configure terminal
interface fastEthernet 0/1
switchport port-security violation restrict
end
```

### 7.3 Shutdown Mode

```
configure terminal
interface fastEthernet 0/1
switchport port-security violation shutdown
end
```

**Default:** The default violation mode is `shutdown`.

## 8. Complete Port Security Configuration

Example: Configure Fa0/1 with:

- Access VLAN 20.
    
- Maximum one secure MAC address.
    
- Sticky MAC learning.
    
- Shutdown violation mode.
    

```
configure terminal

interface fastEthernet 0/1
description SECURE_ADMIN_PC
switchport mode access
switchport access vlan 20
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown

end
copy running-config startup-config
```

## 9. Verify Port Security

Display Port Security status for all interfaces:

```
show port-security
```

Display Port Security information for a specific interface:

```
show port-security interface fastEthernet 0/1
```

Display learned secure MAC addresses:

```
show port-security address
```

Check the interface status:

```
show interfaces status
```

Check the running configuration:

```
show running-config interface fastEthernet 0/1
```

Important information to verify:

- Port Security: Enabled.
    
- Port Status: Secure-up.
    
- Maximum MAC Addresses: 1.
    
- Violation Mode: Shutdown.
    
- Security Violation Count: 0.
    

## 10. Recover an Error-Disabled Port

With shutdown violation mode, a security violation can put the port into an error-disabled state.

First, investigate the violation:

```
show port-security interface fastEthernet 0/1
show logging
```

Remove the unauthorized device and resolve the cause.

Then manually recover the interface:

```
configure terminal
interface fastEthernet 0/1
shutdown
no shutdown
end
```

Verify:

```
show interfaces status
show port-security interface fastEthernet 0/1
```

**Important:** Do not repeatedly re-enable a port without identifying and resolving the cause of the security violation.

## 11. Remove Port Security

To disable Port Security on Fa0/1:

```
configure terminal
interface fastEthernet 0/1
no switchport port-security
end
```

To remove sticky MAC learning configuration:

```
configure terminal
interface fastEthernet 0/1
no switchport port-security mac-address sticky
end
```

To remove a manually configured secure MAC address:

```
configure terminal
interface fastEthernet 0/1
no switchport port-security mac-address 0011.2233.4455
end
```

Verify:

```
show port-security interface fastEthernet 0/1
```

## 12. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Port Security cannot be enabled|Interface is configured as a trunk or dynamic port|Configure it as an access port|
|Unauthorized device cannot connect|MAC address limit reached|Verify authorized devices and maximum MAC addresses|
|Port becomes err-disabled|Shutdown violation occurred|Investigate and recover the interface|
|Sticky MAC not appearing|No device has transmitted traffic yet|Connect the authorized device and generate traffic|
|Security violation count increases|Unauthorized MAC addresses detected|Inspect connected devices|
|Device loses connectivity|MAC address changed or another device was connected|Verify secure MAC address entries|

Useful commands:

```
show port-security
show port-security interface fastEthernet 0/1
show port-security address
show interfaces status
show logging
```

## 13. Best Practices

- Enable Port Security on access ports where appropriate.
    
- Use a maximum MAC address count suitable for the connected device.
    
- Prefer sticky learning for small networks where automatic MAC learning is useful.
    
- Use static secure MAC addresses when strict device authorization is required.
    
- Choose the violation mode according to your security policy.
    
- Investigate violations before recovering disabled interfaces.
    
- Avoid applying Port Security to trunk links unless the platform and design explicitly support the intended configuration.
    
- Save the configuration after learning sticky MAC addresses.
    
- Document authorized devices and their MAC addresses.
    

## 14. Command Reference

|Command|Purpose|
|---|---|
|`switchport mode access`|Configure access mode|
|`switchport port-security`|Enable Port Security|
|`switchport port-security maximum 1`|Allow one secure MAC address|
|`switchport port-security mac-address sticky`|Enable sticky learning|
|`switchport port-security mac-address XXXX.XXXX.XXXX`|Configure a static secure MAC|
|`switchport port-security violation protect`|Configure protect mode|
|`switchport port-security violation restrict`|Configure restrict mode|
|`switchport port-security violation shutdown`|Configure shutdown mode|
|`show port-security`|Display Port Security status|
|`show port-security interface fa0/1`|Display interface security details|
|`show port-security address`|Display secure MAC addresses|
|`no switchport port-security`|Disable Port Security|

## 15. Practical Lab Exercises

### Exercise 1 — Enable Port Security

```
configure terminal
interface fastEthernet 0/1
switchport mode access
switchport port-security
end
```

### Exercise 2 — Allow Only One MAC Address

```
configure terminal
interface fastEthernet 0/1
switchport port-security maximum 1
end
```

### Exercise 3 — Enable Sticky Learning

```
configure terminal
interface fastEthernet 0/1
switchport port-security mac-address sticky
end
```

### Exercise 4 — Configure Shutdown Violation Mode

```
configure terminal
interface fastEthernet 0/1
switchport port-security violation shutdown
end
```

### Exercise 5 — Verify Configuration

```
show port-security
show port-security interface fastEthernet 0/1
show port-security address
```

### Exercise 6 — Save Configuration

```
copy running-config startup-config
```

## 16. Related Notes

- [[Configure Interface Description]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Configure Port Speed and Duplex]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Save and Backup Switch Configuration]]
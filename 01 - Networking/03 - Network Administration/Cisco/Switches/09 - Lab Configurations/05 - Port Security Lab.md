# Port Security Lab

## 1. Lab Overview

### Objective

Configure and test Cisco switch port security to control which devices can connect to access ports.

In this lab, you will:

- Enable port security.
    
- Limit the number of MAC addresses per port.
    
- Configure sticky MAC address learning.
    
- Configure static secure MAC addresses.
    
- Test violation modes.
    
- Identify security violations.
    
- Recover an err-disabled interface.
    

### Hardware

|Component|Description|
|---|---|
|Switch|Cisco Catalyst WS-C2960+48PST-L|
|IOS|15.2(4)E8|
|End devices|Two or three PCs|
|Connections|Ethernet cables|
|Access interfaces|FastEthernet ports|

## 2. Lab Topology

Connect two PCs to the same switch.

```
       PC1                    PC2
        |                      |
        |                      |
     Fa0/1                  Fa0/2
        |                      |
   +-----------------------------+
   |       CATALYST 2960+         |
   |                             |
   |       PORT SECURITY         |
   +-----------------------------+
```

### IP Addressing Plan

|Device|IP address|Subnet mask|
|---|---|---|
|PC1|192.168.20.10|255.255.255.0|
|PC2|192.168.20.11|255.255.255.0|

Both PCs are connected to access ports in VLAN 20.

## 3. Step 1 - Prepare the Switch

Connect to the switch:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

Enter privileged EXEC mode:

```
Switch> enable
```

Check the switch:

```
Switch# show version
Switch# show interfaces status
Switch# show vlan brief
```

Create VLAN 20 if it does not exist:

```
Switch# configure terminal

Switch(config)# vlan 20
Switch(config-vlan)# name ADMIN
Switch(config-vlan)# exit

Switch(config)# end
```

## 4. Step 2 - Configure the Access Port

Use Fa0/1 for PC1.

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# description PC1_PORT
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# no shutdown

Switch(config-if)# end
```

Verify:

```
Switch# show interfaces fastEthernet 0/1 switchport
Switch# show interfaces status
```

## 5. Step 3 - Enable Port Security

Enable port security on Fa0/1:

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security
Switch(config-if)# end
```

Verify:

```
Switch# show port-security interface fastEthernet 0/1
```

Port security is enabled on an access port to restrict the MAC addresses permitted to use that interface.

## 6. Step 4 - Limit the Number of MAC Addresses

Configure the port to accept a maximum of two secure MAC addresses:

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# end
```

Verify:

```
Switch# show port-security interface fastEthernet 0/1
```

Expected maximum:

```
Maximum MAC Addresses : 2
```

The port can learn up to two secure MAC addresses.

## 7. Step 5 - Configure Sticky MAC Learning

Sticky learning allows the switch to dynamically learn MAC addresses and treat them as secure addresses.

Configure:

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# end
```

Connect PC1 to Fa0/1 and generate traffic, for example:

```
ping 192.168.20.1
```

Use an actual reachable destination in your lab.

Check the learned address:

```
Switch# show port-security address
```

Check the interface:

```
Switch# show port-security interface fastEthernet 0/1
```

Inspect the running configuration:

```
Switch# show running-config
```

You should see a learned sticky MAC address after the PC sends traffic.

**Important:** Sticky MAC addresses are part of the running configuration. Save the configuration if you want to preserve them across a reboot.

## 8. Step 6 - Configure a Static Secure MAC Address

You can manually configure a known MAC address instead of learning it dynamically.

Example:

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security mac-address 0011.2233.4455
Switch(config-if)# end
```

Replace `0011.2233.4455` with the actual MAC address of the authorized device.

Find a PC's MAC address:

Linux:

```
ip link
```

Windows:

```
ipconfig /all
```

Verify:

```
Switch# show port-security address
```

## 9. Step 7 - Configure Violation Modes

Port security supports three main violation modes.

|Mode|Behavior|
|---|---|
|Protect|Drops traffic from unauthorized MAC addresses without notifying through a violation counter or syslog message|
|Restrict|Drops unauthorized traffic and increments the violation counter; generates notification|
|Shutdown|Places the interface into an error-disabled state|

### Protect Mode

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security violation protect
Switch(config-if)# end
```

### Restrict Mode

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security violation restrict
Switch(config-if)# end
```

### Shutdown Mode

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport port-security violation shutdown
Switch(config-if)# end
```

**Recommended lab mode:** Shutdown, because it makes the violation visible and allows you to observe the security response.

## 10. Step 8 - Test a Port Security Violation

Configure Fa0/1 with a maximum of one secure MAC address.

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security violation shutdown
Switch(config-if)# end
```

Connect PC1 and generate traffic.

The switch learns PC1's MAC address.

Now disconnect PC1 and connect PC2 to the same interface.

Generate traffic from PC2.

Since PC2 has a different MAC address, the switch detects a security violation.

With shutdown mode, the interface should enter an error-disabled state.

## 11. Step 9 - Verify the Security Violation

Check port security:

```
Switch# show port-security
```

Check the interface:

```
Switch# show port-security interface fastEthernet 0/1
```

Check interface status:

```
Switch# show interfaces status
```

Check logs:

```
Switch# show logging
```

You may see a security violation notification and the interface marked as `err-disabled`.

## 12. Step 10 - Recover the Interface

First, identify the reason for the violation.

```
Switch# show port-security interface fastEthernet 0/1
Switch# show logging
```

Remove the unauthorized device and reconnect the authorized device.

Then manually recover the port:

```
Switch# configure terminal

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# shutdown
Switch(config-if)# no shutdown

Switch(config-if)# end
```

Verify:

```
Switch# show interfaces status
Switch# show port-security interface fastEthernet 0/1
```

**Important:** Do not repeatedly re-enable a port without resolving the original security violation.

## 13. Step 11 - Configure Automatic Recovery (Optional)

The switch can automatically recover interfaces disabled by port-security violations.

Example: configure a recovery timer of 300 seconds.

```
Switch# configure terminal

Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300

Switch(config)# end
```

Verify:

```
Switch# show errdisable recovery
```

Automatic recovery does not fix the underlying problem. If the unauthorized device remains connected, another violation can occur.

## 14. Step 12 - Verify the Complete Configuration

Useful commands:

### Port Security Summary

```
Switch# show port-security
```

### Specific Interface

```
Switch# show port-security interface fastEthernet 0/1
```

### Secure MAC Addresses

```
Switch# show port-security address
```

### Interface Status

```
Switch# show interfaces status
```

### Running Configuration

```
Switch# show running-config
```

### MAC Address Table

```
Switch# show mac address-table dynamic
```

## 15. Troubleshooting

### Port Security Command Is Rejected

Check that the interface is configured as an access port:

```
Switch# show interfaces fastEthernet 0/1 switchport
```

Configure:

```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
```

Then retry the port-security configuration.

### Port Enters Err-Disabled State

Check:

```
Switch# show interfaces status
Switch# show port-security interface fastEthernet 0/1
Switch# show logging
```

Identify and resolve the violation before restoring the port.

### Sticky MAC Address Is Not Learned

Check:

- Whether the PC is connected.
    
- Whether the interface is up.
    
- Whether the PC generates traffic.
    
- Whether the port is already in an error-disabled state.
    

Useful commands:

```
Switch# show mac address-table interface fastEthernet 0/1
Switch# show port-security interface fastEthernet 0/1
```

### Authorized Device Cannot Connect

Check:

- Whether the device MAC address matches the configured secure MAC.
    
- Whether the maximum MAC limit has been reached.
    
- Whether an old sticky MAC address is still configured.
    
- Whether the port is error-disabled.
    

## 16. Step 13 - Save the Configuration

When the configuration is correct:

```
Switch# copy running-config startup-config
```

Verify:

```
Switch# show startup-config
```

## 17. Expected Results

|Test|Expected result|
|---|---|
|Port security enabled|Yes|
|Maximum MAC addresses|1|
|Sticky learning|Authorized MAC learned|
|Authorized device|Traffic permitted|
|Unauthorized device|Violation detected|
|Shutdown mode|Interface enters err-disabled|
|Recovery|Interface restored after resolving violation|

## 18. Lab Completion Checklist

- Create VLAN 20.
    
- Configure Fa0/1 as an access port.
    
- Enable port security.
    
- Set maximum MAC addresses to 1.
    
- Enable sticky MAC learning.
    
- Connect PC1 and verify its MAC address.
    
- Configure shutdown violation mode.
    
- Replace PC1 with PC2.
    
- Observe the security violation.
    
- Verify the err-disabled state.
    
- Resolve the violation.
    
- Restore the interface.
    
- Verify the final configuration.
    
- Save the configuration.
    

## 19. Key Concepts

|Concept|Explanation|
|---|---|
|Port Security|Controls permitted MAC addresses on an interface|
|Secure MAC|Authorized MAC address|
|Sticky MAC|Dynamically learned secure MAC address|
|Maximum MAC|Maximum number of secure addresses|
|Protect|Drops unauthorized traffic silently|
|Restrict|Drops traffic and records violations|
|Shutdown|Disables the interface after a violation|
|Err-disabled|Interface disabled due to a detected condition|

## Related Notes

- [[Configure Port Security]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Disable Unused Ports]]
    
- [[Configure VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Spanning Tree Lab]]
    
- [[Troubleshoot Interface Errors]]
    
- [[Show Commands Reference]]
    
- [[My Catalyst 2960+ Switch Configuration]]
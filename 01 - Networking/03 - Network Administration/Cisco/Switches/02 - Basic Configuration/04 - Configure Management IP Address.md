# Configure Management IP Address

## 1. Objective

Configure a management IP address on a Cisco Layer 2 switch using a Switched Virtual Interface (SVI).

The management IP allows administrators to remotely access and manage the switch using protocols such as SSH.

**Important:** A Layer 2 switch does not assign its management IP to a physical switch port. Instead, the IP address is configured on a VLAN interface.

## 2. Requirements

- Cisco Catalyst switch (e.g. WS-C2960+48PST-L)
    
- Console connection or SSH access
    
- Privileged EXEC mode access
    
- Management VLAN
    
- IP address and subnet mask
    
- Default gateway (if remote management across networks is required)
    

Related notes:

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Create and Name VLANs]]
    

## 3. Understand Management SVI

An SVI (Switched Virtual Interface) is a virtual Layer 3 interface associated with a VLAN.

Example network:

|Device|IP Address|
|---|---|
|Router / Gateway|192.168.1.1|
|Switch SW1|192.168.1.2|
|Administrator PC|192.168.1.10|
|Subnet Mask|255.255.255.0|

In this example, VLAN 1 is used for switch management.

## 4. Enter Privileged EXEC Mode

```
Switch> enable
Switch#
```

## 5. Enter Global Configuration Mode

```
Switch# configure terminal
Switch(config)#
```

## 6. Configure the Management VLAN Interface

Enter VLAN 1 interface configuration mode:

```
Switch(config)# interface vlan 1
Switch(config-if)#
```

Assign the management IP address and subnet mask:

```
Switch(config-if)# ip address 192.168.1.2 255.255.255.0
```

Enable the interface:

```
Switch(config-if)# no shutdown
```

Exit interface configuration mode:

```
Switch(config-if)# exit
```

**Note:** The SVI's line protocol becomes operational only when its VLAN exists and has an active member port in the appropriate state. Merely configuring `no shutdown` does not guarantee that the SVI is up.

## 7. Configure Default Gateway

Configure the router's IP address as the switch's default gateway:

```
Switch(config)# ip default-gateway 192.168.1.1
```

The default gateway allows the Layer 2 switch to communicate with management devices outside its local subnet.

## 8. Verify Management IP Configuration

Display interface IP addresses and status:

```
Switch# show ip interface brief
```

Example:

```
Interface              IP-Address      OK? Method Status
Vlan1                  192.168.1.2     YES manual up
```

Check the VLAN interface:

```
Switch# show interfaces vlan 1
```

Check the default gateway:

```
Switch# show running-config
```

Look for:

```
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.1.1
```

## 9. Test Connectivity

From the switch, ping the default gateway:

```
Switch# ping 192.168.1.1
```

From your Arch Linux computer, test connectivity:

```
ping -c 4 192.168.1.2
```

Successful communication confirms IP connectivity between the computer and switch.

## 10. Configure a Dedicated Management VLAN (Optional)

For a more organized network, you can use a dedicated management VLAN instead of VLAN 1.

Example: VLAN 99.

Create the VLAN:

```
Switch# configure terminal
Switch(config)# vlan 99
Switch(config-vlan)# name NET-MGMT
Switch(config-vlan)# exit
```

Configure its SVI:

```
Switch(config)# interface vlan 99
Switch(config-if)# ip address 192.168.99.2 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

Configure the default gateway:

```
Switch(config)# ip default-gateway 192.168.99.1
```

**Important:** VLAN 99 must have an active Layer 2 member port, such as an appropriately configured trunk or access port, for its SVI to become operational.

## 11. Save Configuration

Save the running configuration:

```
Switch# copy running-config startup-config
```

Alternative:

```
Switch# write memory
```

## 12. Troubleshooting

### SVI Status Is Down

Check:

```
Switch# show ip interface brief
Switch# show vlan brief
Switch# show interfaces vlan 1
```

Possible causes:

- VLAN does not exist.
    
- No active access port belongs to the VLAN.
    
- No active trunk carries the VLAN.
    
- The SVI is administratively shut down.
    

### Cannot Ping the Switch

Check:

- IP address and subnet mask.
    
- PC and switch are in the same subnet.
    
- Correct VLAN assignment.
    
- Physical cable and interface status.
    
- Default gateway if communicating across subnets.
    

### Verify Switch Ports

```
Switch# show interfaces status
```

## 13. Important Commands Reference

|Command|Purpose|
|---|---|
|`interface vlan 1`|Enter management SVI|
|`ip address IP MASK`|Assign management IP|
|`no shutdown`|Enable SVI|
|`ip default-gateway IP`|Configure default gateway|
|`show ip interface brief`|Display interface IP status|
|`show interfaces vlan 1`|Inspect management SVI|
|`show vlan brief`|Display VLAN information|
|`show interfaces status`|Display port status|
|`ping IP`|Test connectivity|
|`copy running-config startup-config`|Save configuration|

## 14. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure SSH Access]]
    
- [[Configure Default Gateway]]
    
- [[Save and Backup Switch Configuration]]
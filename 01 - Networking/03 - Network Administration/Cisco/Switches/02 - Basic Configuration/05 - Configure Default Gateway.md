# Configure Default Gateway

## 1. Objective

Configure a default gateway on a Cisco Layer 2 switch to allow the switch to communicate with devices outside its local management subnet.

The default gateway is usually the IP address of the router or Layer 3 device responsible for routing traffic to other networks.

**Important:** On a Layer 2 switch, `ip default-gateway` is used for management traffic. It does not enable the switch to route traffic between VLANs.

## 2. Requirements

- Cisco Catalyst switch (e.g. WS-C2960+48PST-L)
    
- Management IP address configured on an SVI
    
- Router or Layer 3 switch
    
- Console or SSH access
    
- Privileged EXEC mode access
    

Related note: [[Configure Management IP Address]]

## 3. Understand Default Gateway

Example network:

|Device|IP Address|
|---|---|
|Router (Gateway)|192.168.1.1|
|Switch SW1|192.168.1.2|
|Administrator PC|192.168.1.10|
|Subnet Mask|255.255.255.0|

In this example:

- The switch management IP is `192.168.1.2`.
    
- The router gateway is `192.168.1.1`.
    
- The switch uses the router to reach management devices outside its local subnet.
    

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

## 6. Configure the Default Gateway

Use the `ip default-gateway` command:

```
Switch(config)# ip default-gateway 192.168.1.1
```

Replace `192.168.1.1` with the actual IP address of your router.

## 7. Configure a Dedicated Management VLAN (Example)

If using VLAN 99 for switch management:

```
Switch(config)# interface vlan 99
Switch(config-if)# ip address 192.168.99.2 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

Configure the router's management subnet address as the gateway:

```
Switch(config)# ip default-gateway 192.168.99.1
```

**Note:** VLAN 99 must have an active Layer 2 port or trunk carrying that VLAN for its SVI to become operational.

## 8. Verify Default Gateway Configuration

Display the running configuration:

```
Switch# show running-config
```

Look for:

```
ip default-gateway 192.168.99.1
```

You can also inspect the IP configuration:

```
Switch# show ip interface brief
```

## 9. Test Connectivity

Ping the router from the switch:

```
Switch# ping 192.168.99.1
```

From your Arch Linux computer, test the switch management IP:

```
ping -c 4 192.168.99.2
```

Successful replies indicate IP connectivity.

## 10. Save Configuration

Save the running configuration:

```
Switch# copy running-config startup-config
```

Alternative:

```
Switch# write memory
```

## 11. Troubleshooting

### Cannot Reach Devices Outside the Management Subnet

Check:

- Default gateway IP address.
    
- Management IP address and subnet mask.
    
- Router interface status.
    
- VLAN connectivity.
    
- Routing configuration on the router.
    

### Cannot Ping the Default Gateway

Use:

```
Switch# show ip interface brief
Switch# show vlan brief
Switch# show interfaces status
Switch# show running-config
```

Check that:

- The management SVI is up/up.
    
- The router interface is active.
    
- Both devices are configured in the correct subnet.
    
- The management VLAN is carried across the relevant links.
    

## 12. Important Commands Reference

|Command|Purpose|
|---|---|
|`configure terminal`|Enter global configuration mode|
|`ip default-gateway IP`|Configure the default gateway|
|`interface vlan 99`|Enter management SVI|
|`ip address IP MASK`|Configure management IP|
|`no shutdown`|Enable SVI|
|`show running-config`|Inspect active configuration|
|`show ip interface brief`|Display IP interface status|
|`ping IP`|Test connectivity|
|`copy running-config startup-config`|Save configuration|

## 13. Important Distinction: Layer 2 vs Layer 3

|Layer 2 Switch|Layer 3 Switch|
|---|---|
|Uses `ip default-gateway` for management traffic when IP routing is disabled|Can route between networks|
|Does not route between VLANs|Supports inter-VLAN routing|
|Relies on an external router for routing|Can perform routing itself|

On a Layer 3 switch with IP routing enabled, a default route is generally configured using:

```
Switch(config)# ip route 0.0.0.0 0.0.0.0 NEXT_HOP_IP
```

## 14. Related Notes

- [[Cisco Switch Initial Setup]]
    
- [[Configure Management IP Address]]
    
- [[Create and Name VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure SSH Access]]
    
- [[Inter-VLAN Routing]]
    
- [[Save and Backup Switch Configuration]]
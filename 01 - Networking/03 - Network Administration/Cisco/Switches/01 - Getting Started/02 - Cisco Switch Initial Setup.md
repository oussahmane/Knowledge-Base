# Cisco Switch Initial Setup

## 1. Objective

Perform the initial configuration of a Cisco switch after accessing its CLI through a console connection.

## 2. Requirements

- Cisco Catalyst switch (e.g. WS-C2960+48PST-L)
    
- Arch Linux
    
- USB console cable
    
- Picocom
    
- Active console session
    

Related note: [[01 - Connect to Cisco Switch Using Arch Linux]]

## 3. Enter Privileged EXEC Mode

After connecting to the switch:

```
Switch> enable
Switch#
```

## 4. Enter Global Configuration Mode

```
Switch# configure terminal
Switch(config)#
```

## 5. Configure the Switch Hostname

Change the default hostname to identify your switch.

```
Switch(config)# hostname SW1
SW1(config)#
```

## 6. Configure Enable Secret

Set a password to protect privileged EXEC mode.

```
SW1(config)# enable secret YOUR_PASSWORD
```

The `enable secret` command stores an encrypted password rather than plain text.

## 7. Configure Console Password

Protect physical console access.

```
SW1(config)# line console 0
SW1(config-line)# password YOUR_PASSWORD
SW1(config-line)# login
SW1(config-line)# exit
```

## 8. Configure MOTD Banner

Display a warning message when someone connects to the switch.

```
SW1(config)# banner motd # 
Unauthorized access is prohibited!
#
```

## 9. Configure Management IP Address

Assign an IP address to the switch's management VLAN interface.

Example using VLAN 1:

```
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

The management IP allows remote management of the switch over the network.

## 10. Configure Default Gateway

For remote management from another network, configure the default gateway.

```
SW1(config)# ip default-gateway 192.168.1.1
```

Replace the example address with your actual router IP.

## 11. Configure Interface Description

Add a description to a switch interface.

```
SW1(config)# interface fastethernet 0/1
SW1(config-if)# description Connection_to_Admin_PC
SW1(config-if)# exit
```

## 12. Exit Configuration Mode

```
SW1(config)# end
SW1#
```

## 13. Verify Configuration

Check the hostname and general configuration:

```
SW1# show running-config
```

Check interface IP addresses:

```
SW1# show ip interface brief
```

Check VLAN information:

```
SW1# show vlan brief
```

Check interface status:

```
SW1# show interfaces status
```

## 14. Save Configuration

Save the running configuration to startup configuration:

```
SW1# copy running-config startup-config
```

Press Enter if prompted to confirm the destination filename.

Alternative:

```
SW1# write memory
```

## 15. Important Commands Reference

|Command|Purpose|
|---|---|
|`enable`|Enter privileged EXEC mode|
|`configure terminal`|Enter global configuration mode|
|`hostname SW1`|Change switch hostname|
|`enable secret PASSWORD`|Configure privileged password|
|`line console 0`|Configure console line|
|`password PASSWORD`|Set line password|
|`login`|Require password authentication|
|`banner motd`|Configure login banner|
|`interface vlan 1`|Enter VLAN interface configuration|
|`ip address`|Assign management IP|
|`no shutdown`|Enable interface|
|`ip default-gateway`|Configure default gateway|
|`description`|Add interface description|
|`show running-config`|Display active configuration|
|`show ip interface brief`|Display interface IP status|
|`copy running-config startup-config`|Save configuration|

## 16. Related Notes

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Reset Cisco Switch to Factory Defaults]]
    
- [[Configure Cisco Switch Hostname]]
    
- [[Configure Management IP Address]]
    
- [[Configure SSH Access]]
    
- [[Save and Backup Switch Configuration]]
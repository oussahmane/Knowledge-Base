# My Catalyst 2960+ Switch Configuration

## 1. Switch Information

|Property|Value|
|---|---|
|Manufacturer|Cisco|
|Model|Catalyst WS-C2960+48PST-L|
|IOS version|15.2(4)E8|
|IOS image|`c2960-lanbasek9-mz.152-4.E8.bin`|
|System image family|C2960-LANBASEK9-M|
|FastEthernet interfaces|48|
|GigabitEthernet interfaces|4|
|Operating mode|Layer 2 switch|
|Environment|Physical networking lab|

### Useful Identification Commands

```
show version
show inventory
show interfaces status
show ip interface brief
dir flash:
```

## 2. VLAN Design

The following is the intended VLAN naming plan for the lab:

|VLAN ID|Intended name|Purpose|
|---|---|---|
|10|MANAGEMENT|Switch and network-device management|
|20|ADMIN|Administration department|
|30|IT|IT department|
|40|SERVERS|Server network|
|50|GUEST|Guest devices|
|60|PRINTERS|Network printers|
|99|NET-MGMT|Network management|
|999|NATIVE|Native VLAN for trunk links|
|998|UNUSED_PORTS|Optional isolation VLAN for unused ports|

**Note:** VLAN 998 is an optional proposal. VLAN 999 is reserved for the intended native VLAN role. These names describe the lab design, not necessarily the current switch configuration.

## 3. Previously Observed VLAN Configuration

Before the factory reset, the following VLAN table was observed:

|VLAN ID|Observed name|Observed access ports|
|---|---|---|
|1|default|Fa0/37–47, Gi0/1–4|
|10|VLAN0010|None|
|20|VLAN0020|Fa0/1–12|
|30|VLAN0030|Fa0/13–24|
|40|VLAN0040|Fa0/25–36|
|50|test|None|
|99|LAB|None|

This is a historical snapshot, not the current configuration.

## 4. Current Switch State After Factory Reset

The switch was factory-reset on December 15, 2026.

The reset procedure included:

```
enable
erase startup-config
dir flash:
reload
```

The `vlan.dat` file was checked but was not present, so no VLAN database file was deleted.

During the reload:

- Answered `no` to the configuration-save prompt.
    
- Answered `no` to the initial configuration dialog.
    

The subsequent `show vlan brief` confirmed:

- VLAN 1: default.
    
- VLANs 1002–1005: reserved default VLANs.
    
- Fa0/1–48 and Gi0/1–4 assigned to VLAN 1.
    
- Previously configured VLANs were no longer present.
    

**Current baseline:** The switch is in its default Layer 2 configuration following the factory reset. The intended VLAN design has not yet been reapplied.

## 5. Physical Port Reference

The switch has 48 FastEthernet ports and four GigabitEthernet ports.

### Previously Used Port Assignment Plan

|Interface range|Previous assignment|
|---|---|
|Fa0/1–12|VLAN 20|
|Fa0/13–24|VLAN 30|
|Fa0/25–36|VLAN 40|
|Fa0/37–48|No confirmed department assignment|
|Gi0/1–4|No confirmed trunk assignment|

These ranges document the previously observed assignments only. Verify the physical connections before applying them again.

### Interface Inspection

```
show interfaces status
show interfaces description
show interfaces counters
```

## 6. Management Configuration

The intended dedicated network-management VLAN is VLAN 99.

Example addressing plan (not yet confirmed as applied):

|Setting|Example|
|---|---|
|Management VLAN|99|
|Switch management IP|192.168.99.2|
|Subnet mask|255.255.255.0|
|Default gateway|192.168.99.1|

Example configuration:

```
configure terminal

vlan 99
 name NET-MGMT
 exit

interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
 exit

ip default-gateway 192.168.99.1

end
```

For VLAN 99 to become operational, it must exist and have an active member port or trunk in a forwarding state.

The `ip default-gateway` command provides a gateway for management traffic on this Layer 2 switch. It does not enable inter-VLAN routing.

## 7. Trunk Configuration Plan

Intended native VLAN:

```
VLAN 999 - NATIVE
```

Example trunk configuration (apply only to a verified trunk interface):

```
configure terminal

interface gigabitEthernet 0/1
 description UPLINK
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,99,999

end
```

Configure the connected switch or router consistently.

The Catalyst 2960 uses 802.1Q trunking; `switchport trunk encapsulation dot1q` is not required.

No physical trunk assignment has been confirmed after the factory reset.

## 8. Spanning Tree Plan

Spanning Tree Protocol protects the Layer 2 network against switching loops.

Useful commands:

```
show spanning-tree
show spanning-tree summary
show spanning-tree root
```

The intended lab can use Rapid PVST+ if supported and configured consistently across the participating switches.

Example:

```
configure terminal
spanning-tree mode rapid-pvst
end
```

No current STP mode or root-bridge priority has been confirmed after the reset.

## 9. Security Configuration Plan

Potential security features for this lab:

- SSH instead of Telnet for remote administration.
    
- Local administrator account.
    
- Enable secret.
    
- Console authentication.
    
- Port security on appropriate access ports.
    
- PortFast and BPDU Guard on suitable edge ports.
    
- DHCP Snooping on VLANs where DHCP protection is required.
    
- Shutdown of unused interfaces.
    

Useful verification commands:

```
show port-security
show port-security interface fastEthernet 0/1
show ip dhcp snooping
show spanning-tree summary
show running-config
```

No post-reset security configuration has been confirmed.

## 10. Useful Daily Administration Commands

### Device Information

```
show version
show running-config
show startup-config
show clock
```

### VLANs and Trunks

```
show vlan brief
show interfaces trunk
show interfaces switchport
```

### Interfaces

```
show interfaces status
show interfaces description
show interfaces counters errors
```

### MAC Address Table

```
show mac address-table
show mac address-table dynamic
```

### Spanning Tree

```
show spanning-tree
show spanning-tree root
```

### Connectivity

```
show ip interface brief
ping 192.168.99.1
```

## 11. Configuration Change Checklist

Before changing the switch:

- Verify the physical interface and connected device.
    
- Check the current VLAN configuration.
    
- Confirm that the intended VLAN exists.
    
- Verify trunk settings on both ends.
    
- Check the native VLAN.
    
- Check STP status.
    
- Avoid changing active management connectivity unexpectedly.
    
- Record the commands applied.
    
- Verify the resulting configuration.
    

**Lab constraint:** During the educational lab exercises, do not save the configuration unless explicitly deciding to preserve the current lab state.

## 12. Configuration History

|Date|Event|Result|
|---|---|---|
|December 14, 2026|VLAN configuration observed|VLANs 10, 20, 30, 40, 50 and 99 present|
|December 14, 2026|Access-port assignments observed|Fa0/1–12 VLAN 20, Fa0/13–24 VLAN 30, Fa0/25–36 VLAN 40|
|December 15, 2026|Factory reset|Successful|
|December 15, 2026|Post-reset verification|Default VLAN configuration confirmed|

Update this table whenever you make significant changes.

## Related Notes

- [[Identify Switch Model and IOS Version]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Configure SSH Access]]
    
- [[Configure Port Security]]
    
- [[Factory Reset and Recovery]]
    
- [[Show Commands Reference]]
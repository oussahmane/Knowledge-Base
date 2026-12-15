# Troubleshoot VLAN Connectivity

## 1. Overview

VLAN connectivity problems occur when devices cannot communicate as expected within the same VLAN or between different VLANs.

Common causes include:

- Incorrect VLAN assignment.
    
- VLAN does not exist.
    
- Switch port is administratively disabled.
    
- Trunk is not configured correctly.
    
- VLAN is missing from the trunk allowed list.
    
- Native VLAN mismatch.
    
- Spanning Tree Protocol blocking a port.
    
- Incorrect IP address or subnet mask.
    
- Missing or incorrect default gateway.
    
- Inter-VLAN routing is not configured.
    

The goal of troubleshooting is to identify the problem systematically before modifying the configuration.

## 2. Understand the Network Topology

Example network:

```
                 +-------------+
                 |     SW1     |
                 +-------------+
                  |           |
                Fa0/1       Fa0/2
                  |           |
                PC1          PC2
               VLAN 20      VLAN 30
             192.168.20.10 192.168.30.10
                  |
              Gi0/1
                  |
                 SW2
```

Example VLAN configuration:

|VLAN|Name|Network|
|---|---|---|
|10|MANAGEMENT|192.168.10.0/24|
|20|ADMIN|192.168.20.0/24|
|30|IT|192.168.30.0/24|
|40|SERVERS|192.168.40.0/24|
|50|GUEST|192.168.50.0/24|
|60|PRINTERS|192.168.60.0/24|
|99|NET-MGMT|192.168.99.0/24|
|999|NATIVE|No user subnet assumed|

## 3. Step 1: Check Interface Status

First, verify that the switch ports are operational.

```
show interfaces status
```

Check a specific interface:

```
show interfaces fastEthernet 0/1
```

Check all IP interfaces:

```
show ip interface brief
```

### Common interface states

|Status|Meaning|Action|
|---|---|---|
|connected|Link is operational|Continue troubleshooting|
|notconnect|No active physical link|Check cable and connected device|
|disabled|Administratively shut down|Use `no shutdown` if appropriate|
|err-disabled|Interface disabled due to an error|Investigate the cause and recover|

To enable an interface:

```
configure terminal
interface fastEthernet 0/1
no shutdown
end
```

## 4. Step 2: Verify VLAN Existence

Check whether the required VLANs exist:

```
show vlan brief
```

Example:

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- ----------------
1    default                          active
20   ADMIN                            active    Fa0/1-12
30   IT                               active    Fa0/13-24
40   SERVERS                          active    Fa0/25-36
50   GUEST                            active
60   PRINTERS                         active
99   NET-MGMT                         active
999  NATIVE                           active
```

If a VLAN is missing, create it:

```
configure terminal

vlan 20
name ADMIN
exit

end
```

Repeat for the required VLANs.

## 5. Step 3: Verify Access Port Assignment

A device connected to an access port belongs to the VLAN assigned to that port.

Check the interface configuration:

```
show interfaces fastEthernet 0/1 switchport
```

Check VLAN assignments:

```
show vlan brief
```

Example: Assign Fa0/1 to VLAN 20.

```
configure terminal

interface fastEthernet 0/1
switchport mode access
switchport access vlan 20
end
```

Verify:

```
show vlan id 20
```

**Common mistake:** Assigning a device to the wrong VLAN can prevent communication with devices in its intended network.

## 6. Step 4: Verify Trunk Configuration

When multiple switches communicate, trunk links carry traffic for multiple VLANs.

Check trunk status:

```
show interfaces trunk
```

Check the switchport configuration:

```
show interfaces gigabitEthernet 0/1 switchport
```

A trunk should have:

- Operational trunk mode.
    
- Correct native VLAN.
    
- Required VLANs allowed.
    
- Required VLANs active and forwarding.
    

Example trunk configuration:

```
configure terminal

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999
end
```

Configure the corresponding trunk on the other switch.

## 7. Step 5: Check the Allowed VLAN List

A VLAN may exist on both switches but still fail to communicate if it is not allowed on the trunk.

Check:

```
show interfaces trunk
```

Example: Allow VLANs 20, 30, and 40.

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan 20,30,40
end
```

To add VLAN 50 without replacing the existing list:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk allowed vlan add 50
end
```

Verify again:

```
show interfaces trunk
```

**Important:** The command without `add` replaces the existing allowed VLAN list. Use `add` when you want to preserve the existing entries.

## 8. Step 6: Check Native VLAN Configuration

The native VLAN carries untagged traffic on an 802.1Q trunk.

Check:

```
show interfaces trunk
```

If one switch uses VLAN 999 as native VLAN, the other end should use the same VLAN.

Configure:

```
configure terminal

interface gigabitEthernet 0/1
switchport trunk native vlan 999
end
```

Repeat on the other switch.

A native VLAN mismatch can cause unexpected traffic behavior and spanning-tree warnings.

## 9. Step 7: Check Spanning Tree Protocol

STP can block a port to prevent Layer 2 loops.

Check:

```
show spanning-tree
```

Check a specific VLAN:

```
show spanning-tree vlan 20
```

Check an interface:

```
show spanning-tree interface gigabitEthernet 0/1 detail
```

Common port states:

|State|Meaning|
|---|---|
|Forwarding|Port forwards normal traffic|
|Blocking|Port does not forward user traffic|
|Listening|Participating in STP transition|
|Learning|Learning MAC addresses|
|Disabled|Not participating in STP|

If a port is blocking, do not disable STP simply to restore connectivity. Determine whether the blocking state is expected and inspect the topology.

## 10. Step 8: Verify MAC Address Learning

The switch learns MAC addresses from connected devices.

Display the MAC address table:

```
show mac address-table
```

Display dynamic MAC addresses:

```
show mac address-table dynamic
```

Filter by VLAN:

```
show mac address-table vlan 20
```

Filter by interface:

```
show mac address-table interface fastEthernet 0/1
```

If the expected MAC address is missing:

- Check the physical connection.
    
- Check interface status.
    
- Check VLAN assignment.
    
- Generate traffic from the connected device.
    
- Check whether Port Security is blocking traffic.
    

## 11. Step 9: Check IP Configuration

Devices in the same VLAN normally need compatible IP addressing and subnet masks.

Example:

|Device|VLAN|IP Address|Subnet Mask|
|---|---|---|---|
|PC1|20|192.168.20.10|255.255.255.0|
|PC2|20|192.168.20.11|255.255.255.0|
|PC3|30|192.168.30.10|255.255.255.0|

On Linux, inspect the IP configuration:

```
ip address
ip route
```

Test connectivity:

```
ping 192.168.20.11
```

Check the ARP table:

```
ip neigh
```

If two devices are in the same VLAN but cannot communicate, check their IP addresses, subnet masks, firewall rules, and physical connectivity.

## 12. Step 10: Understand Inter-VLAN Routing

Devices in different VLANs are in different Layer 2 broadcast domains.

For example:

- PC1: 192.168.20.10/24, VLAN 20.
    
- PC3: 192.168.30.10/24, VLAN 30.
    

A Layer 2 switch cannot route traffic between these VLANs by itself.

Inter-VLAN communication requires a router or a Layer 3 switch.

Check the configured default gateway on the PCs:

```
ip route
```

Example gateways:

|VLAN|Gateway|
|---|---|
|20|192.168.20.1|
|30|192.168.30.1|
|40|192.168.40.1|

If no router or Layer 3 routing configuration exists, devices in different VLANs will not communicate through IP routing.

## 13. Step 11: Check Port Security

Port Security can block traffic from unauthorized MAC addresses.

Check:

```
show port-security
```

Inspect a specific port:

```
show port-security interface fastEthernet 0/1
```

If the port is err-disabled because of a violation, identify and resolve the cause before recovering it.

## 14. Complete Troubleshooting Workflow

Follow this order when diagnosing VLAN connectivity:

1. Check physical connectivity.
    
2. Check interface status.
    
3. Verify that the VLAN exists.
    
4. Verify access port assignments.
    
5. Verify trunk configuration.
    
6. Check the allowed VLAN list.
    
7. Check native VLAN consistency.
    
8. Inspect STP port states.
    
9. Verify MAC address learning.
    
10. Check IP addresses and subnet masks.
    
11. Verify default gateways and routing.
    
12. Check Port Security and other security features.
    

### Quick command checklist

```
show interfaces status
show vlan brief
show interfaces trunk
show interfaces fastEthernet 0/1 switchport
show spanning-tree
show mac address-table
show port-security
show ip interface brief
show running-config
```

## 15. Common VLAN Connectivity Problems

|Problem|Possible cause|Useful command|
|---|---|---|
|PC cannot communicate with another PC in the same VLAN|Incorrect VLAN or IP configuration|`show vlan brief`|
|VLAN works on one switch but not another|VLAN missing or not allowed on trunk|`show interfaces trunk`|
|Trunk is not operational|Incorrect interface configuration or physical link|`show interfaces status`|
|Native VLAN mismatch|Different native VLANs on trunk endpoints|`show interfaces trunk`|
|Port is not forwarding|STP blocking or interface issue|`show spanning-tree`|
|MAC address is missing|No traffic, wrong VLAN, or security restriction|`show mac address-table`|
|Different VLANs cannot communicate|No inter-VLAN routing|Check gateway and router|
|DHCP client receives no IP address|DHCP server or snooping issue|`show ip dhcp snooping`|

## 16. Best Practices

- Maintain a documented VLAN and port assignment plan.
    
- Use consistent VLAN IDs and names across switches.
    
- Configure trunk links explicitly.
    
- Keep native VLAN settings consistent.
    
- Allow only required VLANs on trunks.
    
- Use STP to prevent Layer 2 loops.
    
- Enable appropriate security features.
    
- Verify changes before saving the configuration.
    
- Keep a backup of the working configuration.
    

## Related Notes

- [[Create and Name VLANs]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Configure Native VLAN]]
    
- [[Verify VLAN Configuration]]
    
- [[Configure Spanning Tree Protocol]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Configure Port Security]]
    
- [[Configure DHCP Snooping (if supported)]]
    
- [[Show Commands Reference]]
    
- [[Save and Backup Switch Configuration]]
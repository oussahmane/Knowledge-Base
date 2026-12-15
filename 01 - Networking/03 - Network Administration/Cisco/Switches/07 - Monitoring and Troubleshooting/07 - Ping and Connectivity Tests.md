# Ping and Connectivity Tests

## 1. Overview

Ping and connectivity tests are essential network troubleshooting techniques.

They help administrators verify whether devices can communicate across a network and identify where connectivity problems occur.

Common tools include:

- `ping`: Tests IP connectivity using ICMP Echo messages.
    
- `traceroute`: Identifies the network path toward a destination.
    
- `show ip interface brief`: Checks switch interface IP status.
    
- `show interfaces`: Displays interface information and errors.
    
- `show arp`: Displays IP-to-MAC address mappings.
    

## 2. Understand ICMP

ICMP (Internet Control Message Protocol) is used by network devices to exchange diagnostic and error information.

Ping uses two main ICMP message types:

|ICMP Type|Message|Purpose|
|---|---|---|
|8|Echo Request|Sent by the device initiating the ping|
|0|Echo Reply|Returned by the destination|

If the destination responds, the source receives an Echo Reply.

**Important:** A failed ping does not always mean the destination is offline. Firewalls and security policies may block ICMP traffic.

## 3. Test Connectivity from Arch Linux

### Step 1: Check the local IP configuration

```
ip address
```

Display the routing table:

```
ip route
```

Check the default gateway and network interfaces.

### Step 2: Ping the local gateway

Example:

```
ping -c 4 192.168.1.1
```

The `-c 4` option sends four packets.

### Step 3: Ping another computer

```
ping -c 4 192.168.1.10
```

### Step 4: Ping a remote IP address

```
ping -c 4 8.8.8.8
```

This tests connectivity to an external IP address without depending on DNS resolution.

### Step 5: Test DNS resolution

```
ping -c 4 google.com
```

If pinging an IP works but pinging a hostname fails, investigate DNS configuration.

Check DNS configuration:

```
resolvectl status
```

## 4. Ping from Cisco IOS

Cisco switches also support the ping command.

### Basic ping

```
ping 192.168.1.10
```

The switch sends ICMP Echo Requests to the destination.

### Ping a switch management address

```
ping 192.168.99.1
```

### Extended ping

```
ping
```

The interactive extended ping allows you to specify parameters such as:

- Destination IP address.
    
- Repeat count.
    
- Datagram size.
    
- Timeout.
    
- Source address or interface.
    

Extended ping is useful when testing connectivity from a particular source interface.

## 5. Understand Ping Results

Example successful ping:

```
PING 192.168.1.1: 56 data bytes
64 bytes from 192.168.1.1: icmp_seq=1 ttl=64 time=1.2 ms
64 bytes from 192.168.1.1: icmp_seq=2 ttl=64 time=1.1 ms
64 bytes from 192.168.1.1: icmp_seq=3 ttl=64 time=1.3 ms
64 bytes from 192.168.1.1: icmp_seq=4 ttl=64 time=1.2 ms
```

Common results:

|Result|Meaning|
|---|---|
|Reply received|Destination responded|
|Request timed out|No reply received before timeout|
|Destination Host Unreachable|A device reports that the destination cannot be reached|
|Network Unreachable|No usable route to the destination network|
|100% packet loss|No responses received|

### Packet loss

At the end of a Linux ping test, statistics are displayed.

Example:

```
4 packets transmitted, 4 received, 0% packet loss
```

Packet loss can indicate:

- Network congestion.
    
- Physical layer problems.
    
- Unstable connections.
    
- Firewall filtering.
    
- Routing problems.
    

### Latency

Latency is the time required for a packet to travel to the destination and for the response to return.

It is measured in milliseconds (ms).

Lower latency generally indicates a faster response.

## 6. Step 1: Test Local Connectivity

Before testing remote destinations, verify the local network.

On Linux:

```
ip address
ip route
```

Test the local interface:

```
ping -c 4 127.0.0.1
```

Test the device's own LAN address:

```
ping -c 4 192.168.1.10
```

Then test another device on the same subnet:

```
ping -c 4 192.168.1.20
```

This helps distinguish local configuration problems from network connectivity problems.

## 7. Step 2: Check the Default Gateway

The default gateway is used to reach destinations outside the local subnet.

On Linux:

```
ip route
```

Example:

```
default via 192.168.1.1 dev enp1s0
192.168.1.0/24 dev enp1s0 proto kernel
```

Test the gateway:

```
ping -c 4 192.168.1.1
```

On a Cisco Layer 2 switch, inspect the configuration:

```
show running-config
```

Look for:

```
ip default-gateway 192.168.99.1
```

A Layer 2 switch uses this gateway for management traffic destined for other IP networks.

## 8. Step 3: Test VLAN Connectivity

Devices in the same VLAN can communicate at Layer 2 when their physical connectivity and IP configurations are correct.

Example:

|Device|VLAN|IP Address|
|---|---|---|
|PC1|20|192.168.20.10/24|
|PC2|20|192.168.20.11/24|

From PC1:

```
ping -c 4 192.168.20.11
```

If the ping fails, check the switch:

```
show vlan brief
show interfaces status
show mac address-table vlan 20
show spanning-tree vlan 20
```

Verify:

- Both ports belong to VLAN 20.
    
- Both interfaces are operational.
    
- MAC addresses are being learned.
    
- STP is forwarding traffic on the required path.
    

See [[Troubleshoot VLAN Connectivity]].

## 9. Step 4: Test Trunk Connectivity

When devices communicate through different switches, verify the trunk connection.

On Cisco IOS:

```
show interfaces trunk
```

Check:

- Trunk operational status.
    
- Allowed VLANs.
    
- Native VLAN.
    
- VLANs active and forwarding.
    

Example:

```
show mac address-table vlan 20
```

If the remote device's MAC address is not learned, investigate the trunk and VLAN configuration.

See [[Troubleshoot Trunk Ports]].

## 10. Step 5: Test Inter-VLAN Connectivity

Different VLANs belong to different Layer 2 broadcast domains.

Example:

|Device|VLAN|IP Address|Gateway|
|---|---|---|---|
|PC1|20|192.168.20.10/24|192.168.20.1|
|PC2|30|192.168.30.10/24|192.168.30.1|

From PC1:

```
ping -c 4 192.168.30.10
```

If the ping fails, verify:

- Correct IP addresses and subnet masks.
    
- Correct default gateways.
    
- Router or Layer 3 switch configuration.
    
- VLANs carried across trunks.
    
- Routing and firewall policies.
    

**Important:** Your Catalyst 2960 is primarily a Layer 2 switch. Inter-VLAN communication requires an external router or a Layer 3 device configured to route between VLANs.

## 11. Step 6: Use Traceroute

Traceroute helps identify the network path toward a destination.

### From Arch Linux

```
traceroute 8.8.8.8
```

If it is not installed:

```
sudo pacman -S traceroute
```

You can also use:

```
tracepath 8.8.8.8
```

### From Cisco IOS

```
traceroute 8.8.8.8
```

Traceroute displays intermediate routers along the path.

An asterisk (`*`) means no response was received within the probe timeout. Some routers filter or deprioritize traceroute probes, so an asterisk does not necessarily indicate a broken route.

## 12. Step 7: Check ARP and Neighbor Information

ARP (Address Resolution Protocol) maps IPv4 addresses to MAC addresses on a local network.

On Linux:

```
ip neigh
```

Display the ARP table on Cisco IOS:

```
show arp
```

If a local device cannot be reached, check whether its IP-to-MAC mapping is available.

For IPv6, use Neighbor Discovery instead:

```
ip -6 neigh
```

## 13. Step 8: Check Physical Interface Problems

If connectivity is intermittent, inspect interface statistics.

On Cisco IOS:

```
show interfaces status
show interfaces fastEthernet 0/1
show interfaces counters errors
```

Look for:

- CRC errors.
    
- Input errors.
    
- Output errors.
    
- Collisions.
    
- Interface resets.
    

On Linux:

```
ip -s link
```

This displays interface traffic and error counters.

See [[Troubleshoot Interface Errors]].

## 14. Step 9: Test DNS Connectivity

Ping an IP address to test IP reachability:

```
ping -c 4 8.8.8.8
```

Test a hostname:

```
ping -c 4 google.com
```

If the IP ping succeeds but hostname resolution fails, investigate DNS.

Check DNS configuration:

```
resolvectl status
```

Test DNS resolution:

```
getent hosts google.com
```

**Important:** A failed hostname ping can also result from ICMP filtering. Use a DNS lookup tool to distinguish DNS failures from ping filtering.

## 15. Common Connectivity Problems

|Problem|Possible cause|Recommended action|
|---|---|---|
|Cannot ping local gateway|Incorrect IP, cable, VLAN, or gateway|Check local configuration and switch port|
|Cannot ping same-VLAN device|Wrong VLAN or subnet configuration|Check VLAN assignment and IP settings|
|Can ping local devices but not remote networks|Missing gateway or routing|Check default route and router|
|Can ping IP but not hostname|DNS problem|Check DNS configuration|
|Intermittent ping|Packet loss or unstable link|Inspect interface counters|
|Traceroute shows asterisks|Intermediate devices may filter probes|Verify using other connectivity tests|
|Devices in different VLANs cannot communicate|Inter-VLAN routing unavailable|Check router or Layer 3 switch|
|High latency|Congestion or network path problems|Investigate traffic and interfaces|

## 16. Complete Troubleshooting Workflow

Follow this sequence when diagnosing connectivity:

1. Check the local IP configuration.
    
2. Verify the physical interface is up.
    
3. Ping the local device.
    
4. Ping another device in the same VLAN.
    
5. Ping the default gateway.
    
6. Verify VLAN membership.
    
7. Check trunk configuration if another switch is involved.
    
8. Verify MAC address learning.
    
9. Check routing for remote networks.
    
10. Test external IP connectivity.
    
11. Test DNS resolution.
    
12. Use traceroute to investigate the network path.
    
13. Inspect interface error counters.
    

### Essential Linux commands

```
ip address
ip route
ip neigh

ping -c 4 127.0.0.1
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8

traceroute 8.8.8.8
tracepath 8.8.8.8

ip -s link
resolvectl status
getent hosts google.com
```

### Essential Cisco commands

```
show ip interface brief
show interfaces status
show interfaces
show vlan brief
show interfaces trunk
show mac address-table
show arp
show spanning-tree
show logging
```

## 17. Lab Exercise

### Objective

Test connectivity between two PCs connected to the same VLAN on a Cisco switch.

### Topology

```
              +-------------+
              |     SW1     |
              +-------------+
                |         |
              Fa0/1     Fa0/2
                |         |
               PC1       PC2
             VLAN 20   VLAN 20
```

### IP configuration

|Device|IP Address|Subnet Mask|
|---|---|---|
|PC1|192.168.20.10|255.255.255.0|
|PC2|192.168.20.11|255.255.255.0|

### Tasks

1. Create VLAN 20.
    
2. Assign Fa0/1 and Fa0/2 to VLAN 20.
    
3. Connect both PCs.
    
4. Configure the IP addresses.
    
5. Ping PC2 from PC1.
    
6. Inspect the MAC address table.
    
7. Check interface status.
    
8. Test connectivity after changing PC2's IP to an incorrect subnet.
    
9. Restore the correct IP address and test again.
    

### Switch configuration

```
enable
configure terminal

vlan 20
name ADMIN
exit

interface fastEthernet 0/1
switchport mode access
switchport access vlan 20
no shutdown
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
no shutdown
exit

end
copy running-config startup-config
```

### Test from PC1

```
ping -c 4 192.168.20.11
```

### Verify on the switch

```
show vlan brief
show interfaces status
show mac address-table vlan 20
```

### Expected result

PC1 and PC2 should successfully communicate because they belong to the same VLAN and IP subnet.

## 18. Best Practices

- Test connectivity from local to remote destinations in sequence.
    
- Verify IP addresses and subnet masks.
    
- Check default gateways.
    
- Use traceroute when investigating routing problems.
    
- Inspect ARP and MAC address tables.
    
- Monitor packet loss and latency.
    
- Check interface counters when connectivity is unstable.
    
- Remember that firewalls can block ICMP.
    
- Document network addressing and VLAN assignments.
    

## Related Notes

- [[Troubleshoot VLAN Connectivity]]
    
- [[Troubleshoot Trunk Ports]]
    
- [[Troubleshoot Interface Errors]]
    
- [[Check MAC Address Table]]
    
- [[Configure Management IP Address]]
    
- [[Configure Default Gateway]]
    
- [[Verify Switching and MAC Address Table]]
    
- [[Show Commands Reference]]
    
- [[Configure Spanning Tree Protocol]]
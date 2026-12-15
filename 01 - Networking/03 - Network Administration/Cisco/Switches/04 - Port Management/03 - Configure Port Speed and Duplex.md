# Configure Port Speed and Duplex

## 1. Objective

Learn how to configure and verify Ethernet interface speed and duplex settings on a Cisco Catalyst switch.

Two important interface parameters are:

- **Speed:** Determines the data transmission rate of an Ethernet interface.
    
- **Duplex:** Determines whether an interface can transmit and receive data simultaneously.
    

Correct speed and duplex configuration helps maintain reliable network connectivity and avoid performance problems.

## 2. Speed and Duplex Explained

### Speed

Speed defines the interface's transmission rate.

Common Ethernet speeds:

|Speed|Description|
|---|---|
|10 Mbps|Ethernet|
|100 Mbps|Fast Ethernet|
|1000 Mbps|Gigabit Ethernet|

Your Catalyst 2960 has:

- FastEthernet ports: 10/100 Mbps.
    
- GigabitEthernet ports: 10/100/1000 Mbps.
    

### Duplex

There are two main duplex modes:

|Mode|Description|
|---|---|
|Half duplex|Can transmit or receive, but not both simultaneously|
|Full duplex|Can transmit and receive simultaneously|

**Full duplex** is preferred for modern switched Ethernet connections.

## 3. Automatic Negotiation

Cisco switches generally use automatic negotiation by default.

The interface automatically negotiates its speed and duplex with the connected device.

To configure automatic negotiation:

```
configure terminal
interface fastEthernet 0/1
speed auto
duplex auto
end
```

Automatic negotiation is generally recommended when both connected devices support it.

## 4. Configure Port Speed Manually

To configure Fa0/1 at 100 Mbps:

```
configure terminal
interface fastEthernet 0/1
speed 100
end
```

Other possible settings on a FastEthernet interface include:

```
speed 10
speed 100
speed auto
```

The available options depend on the interface hardware.

## 5. Configure Duplex Manually

To configure Fa0/1 as full duplex:

```
configure terminal
interface fastEthernet 0/1
duplex full
end
```

Available duplex settings:

```
duplex auto
duplex full
duplex half
```

## 6. Configure Speed and Duplex Together

Example: Configure Fa0/1 at 100 Mbps and full duplex.

```
configure terminal
interface fastEthernet 0/1
speed 100
duplex full
end
```

Verify the configuration:

```
show interfaces fastEthernet 0/1
```

## 7. Configure GigabitEthernet Interfaces

Your Catalyst 2960 also has GigabitEthernet interfaces.

Example:

```
configure terminal
interface gigabitEthernet 0/1
speed auto
duplex auto
end
```

For gigabit copper Ethernet, automatic negotiation is normally recommended. Do not assume that every speed or duplex combination available on FastEthernet is supported on GigabitEthernet.

## 8. Configure Multiple Interfaces

You can use `interface range` to configure several ports.

Example: Configure Fa0/1 through Fa0/4 at 100 Mbps full duplex:

```
configure terminal
interface range fastEthernet 0/1 - 4
speed 100
duplex full
end
```

**Important:** Make sure all selected interfaces support the requested settings and that connected devices are configured compatibly.

## 9. Verify Speed and Duplex

Display detailed information for an interface:

```
show interfaces fastEthernet 0/1
```

Look for output similar to:

```
Full-duplex, 100Mb/s
```

Display interface status:

```
show interfaces status
```

Example:

```
Port      Name          Status       Vlan   Duplex  Speed
Fa0/1     PC_ADMIN_01   connected    20     a-full  a-100
Fa0/2     PC_ADMIN_02   connected    20     a-full  a-100
Gi0/1     TRUNK_TO_SW2  connected    trunk  a-full  a-1000
```

The `a-` prefix indicates that the value was negotiated automatically.

Display the interface configuration:

```
show running-config interface fastEthernet 0/1
```

## 10. Restore Automatic Negotiation

To restore automatic speed and duplex negotiation:

```
configure terminal
interface fastEthernet 0/1
speed auto
duplex auto
end
```

Verify:

```
show interfaces fastEthernet 0/1
```

## 11. Duplex Mismatch

A duplex mismatch occurs when two connected Ethernet devices use different duplex settings.

Example:

|Switch Port|Connected Device|
|---|---|
|100 Mbps Full Duplex|100 Mbps Half Duplex|

Possible symptoms:

- Slow network performance.
    
- Packet loss.
    
- High collision counts on half-duplex links.
    
- CRC errors.
    
- Late collisions.
    
- Unstable connectivity.
    

### Troubleshooting Commands

```
show interfaces fastEthernet 0/1
show interfaces counters errors
show interfaces status
show logging
```

### Solution

Check both ends of the connection.

The recommended approach is to use automatic negotiation on both devices whenever possible.

If manual settings are required, configure compatible speed and duplex settings on both ends.

## 12. Best Practices

- Prefer automatic negotiation for normal Ethernet connections.
    
- Use matching speed and duplex settings at both ends when configuring manually.
    
- Avoid mixing automatic negotiation on one end with forced settings on the other.
    
- Check interface counters when investigating performance problems.
    
- Do not configure unsupported speeds or duplex modes.
    
- Document special interface configurations.
    
- Save the configuration after making changes.
    

## 13. Command Reference

|Command|Purpose|
|---|---|
|`speed auto`|Enable automatic speed negotiation|
|`speed 100`|Set speed to 100 Mbps|
|`speed 10`|Set speed to 10 Mbps|
|`duplex auto`|Enable automatic duplex negotiation|
|`duplex full`|Set full duplex|
|`duplex half`|Set half duplex|
|`show interfaces fa0/1`|Display speed, duplex and interface statistics|
|`show interfaces status`|Display interface speed and duplex|
|`show interfaces counters errors`|Display interface error counters|
|`copy running-config startup-config`|Save configuration|

## 14. Practical Lab Exercises

### Exercise 1 — Check Current Settings

```
show interfaces fastEthernet 0/1
```

Identify the current speed and duplex mode.

### Exercise 2 — Configure 100 Mbps Full Duplex

```
configure terminal
interface fastEthernet 0/1
speed 100
duplex full
end
```

### Exercise 3 — Verify the Configuration

```
show interfaces fastEthernet 0/1
show interfaces status
```

### Exercise 4 — Restore Automatic Negotiation

```
configure terminal
interface fastEthernet 0/1
speed auto
duplex auto
end
```

### Exercise 5 — Save the Configuration

```
copy running-config startup-config
```

## 15. Related Notes

- [[Configure Interface Description]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Save and Backup Switch Configuration]]
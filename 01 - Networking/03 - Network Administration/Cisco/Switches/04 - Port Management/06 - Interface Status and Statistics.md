# Interface Status and Statistics

## 1. Objective

Learn how to monitor Cisco switch interfaces using IOS show commands.

Interface status and statistics help network administrators:

- Monitor interface availability.
    
- Identify physical connectivity problems.
    
- Check speed and duplex settings.
    
- Monitor incoming and outgoing traffic.
    
- Detect packet errors and collisions.
    
- Troubleshoot network performance issues.
    

## 2. Display Interface Status

Use:

```
enable
show interfaces status
```

Example output:

```
Port      Name              Status       Vlan   Duplex  Speed Type
Fa0/1     PC_ADMIN_01       connected    20     a-full  a-100  10/100BaseTX
Fa0/2     PC_ADMIN_02       connected    20     a-full  a-100  10/100BaseTX
Fa0/13    PC_IT_01           notconnect   30     auto    auto   10/100BaseTX
Fa0/25    SERVER_01          connected    40     a-full  a-100  10/100BaseTX
Gi0/1     TRUNK_TO_SW2      connected    trunk  a-full  a-1000 10/100/1000BaseTX
```

### Understanding the Output

|Field|Description|
|---|---|
|Port|Interface identifier|
|Name|Interface description|
|Status|Physical and administrative status|
|Vlan|Assigned access VLAN or trunk|
|Duplex|Current duplex mode|
|Speed|Negotiated interface speed|
|Type|Interface hardware type|

### Common Interface Status Values

|Status|Meaning|
|---|---|
|connected|Physical link is operational|
|notconnect|No active physical connection|
|disabled|Interface administratively shut down|
|err-disabled|Interface disabled because of an error condition|
|monitoring|Interface is being monitored|

## 3. Display Detailed Interface Information

To inspect a specific interface:

```
show interfaces fastEthernet 0/1
```

Example output:

```
FastEthernet0/1 is up, line protocol is up
  Hardware is Fast Ethernet, address is 001b.0c12.3456
  MTU 1500 bytes, BW 100000 Kbit/sec
  Full-duplex, 100Mb/s
  5 minute input rate 1000 bits/sec, 2 packets/sec
  5 minute output rate 2000 bits/sec, 3 packets/sec
  100 packets input, 12000 bytes
  0 input errors, 0 CRC
  150 packets output, 18000 bytes
  0 output errors, 0 collisions
```

The exact output varies depending on interface activity and IOS version.

Important information:

- Interface operational state.
    
- Line protocol state.
    
- MAC address.
    
- MTU and bandwidth.
    
- Speed and duplex.
    
- Traffic rates.
    
- Input and output packet counters.
    
- Interface errors.
    

## 4. Understand Interface and Line Protocol Status

Cisco interfaces report two important states.

|State|Meaning|
|---|---|
|up/up|Physical interface and line protocol are operational|
|down/down|Physical link is down|
|up/down|Physical link is active, but line protocol is down|
|administratively down/down|Interface was disabled using `shutdown`|

Example:

```
FastEthernet0/1 is up, line protocol is up
```

This indicates that the interface is operational.

If you see:

```
FastEthernet0/1 is administratively down, line protocol is down
```

Enable it with:

```
configure terminal
interface fastEthernet 0/1
no shutdown
end
```

## 5. Display Interface Statistics

Use:

```
show interfaces
```

This displays detailed statistics for all interfaces.

To inspect one interface:

```
show interfaces fastEthernet 0/1
```

Important statistics include:

|Statistic|Description|
|---|---|
|Input packets|Packets received by the interface|
|Output packets|Packets transmitted by the interface|
|Input bytes|Total received bytes|
|Output bytes|Total transmitted bytes|
|Input errors|Errors detected on received packets|
|Output errors|Errors detected during transmission|
|CRC|Cyclic Redundancy Check errors|
|Collisions|Ethernet collisions|
|Drops|Packets discarded by the interface|

## 6. Check Interface Errors

Use:

```
show interfaces counters errors
```

This command provides an overview of interface error counters.

Common errors:

|Error|Possible meaning|
|---|---|
|CRC|Frame integrity error, often associated with cabling or physical-layer problems|
|Input errors|General receive-side errors|
|Output errors|Transmission problems|
|Collisions|Ethernet collisions, normally associated with half-duplex operation|
|Late collisions|Collisions occurring outside the normal collision window|
|Runts|Frames smaller than the minimum Ethernet frame size|
|Giants|Frames larger than the accepted maximum|

### Troubleshooting CRC Errors

Possible causes:

- Damaged Ethernet cable.
    
- Poor cable termination.
    
- Faulty network interface.
    
- Physical-layer interference.
    

Check the interface:

```
show interfaces fastEthernet 0/1
```

Inspect or replace the cable if necessary, then monitor whether the error counter continues increasing.

## 7. Monitor Interface Traffic

Display traffic statistics:

```
show interfaces fastEthernet 0/1
```

Look for:

```
5 minute input rate 1000 bits/sec, 2 packets/sec
5 minute output rate 2000 bits/sec, 3 packets/sec
```

These values represent average traffic rates over the preceding five minutes.

You can also inspect the traffic counters:

```
show interfaces counters
```

Available commands and output details depend on the switch model and IOS version.

## 8. Check Interface Descriptions

Display interface descriptions:

```
show interfaces description
```

Example:

```
Interface       Status         Protocol Description
Fa0/1           up             up       PC_ADMIN_01
Fa0/13          up             up       PC_IT_01
Fa0/25          up             up       SERVER_01
Gi0/1           up             up       TRUNK_TO_SW2
```

Descriptions help identify which devices are connected to each port.

## 9. Check Speed and Duplex

Display interface speed and duplex:

```
show interfaces status
```

For detailed information:

```
show interfaces fastEthernet 0/1
```

Example:

```
Full-duplex, 100Mb/s
```

The `a-full` and `a-100` values in `show interfaces status` indicate automatically negotiated full duplex and 100 Mbps.

A duplex mismatch can cause poor performance and errors.

Related note:

[[Configure Port Speed and Duplex]]

## 10. Clear Interface Counters

To reset interface statistics:

```
clear counters fastEthernet 0/1
```

The switch may ask for confirmation.

To clear counters on all interfaces:

```
clear counters
```

Then check the counters again:

```
show interfaces fastEthernet 0/1
```

**Important:** Clearing counters resets statistics, not the interface configuration or physical connection. Record important statistics before clearing them if you need historical information.

## 11. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Interface down/down|Cable disconnected or device powered off|Check physical connectivity|
|Interface administratively down|`shutdown` configured|Use `no shutdown`|
|Interface up/down|Line protocol problem|Investigate physical or protocol conditions|
|High CRC errors|Damaged cable or physical-layer problem|Inspect or replace cable|
|High collisions|Duplex mismatch or legacy half-duplex connection|Verify duplex settings|
|High output errors|Transmission or hardware problem|Inspect interface statistics and connected equipment|
|Interface err-disabled|Security violation or another error condition|Check logs and investigate the cause|

Useful troubleshooting commands:

```
show interfaces status
show interfaces fastEthernet 0/1
show interfaces counters errors
show logging
show running-config interface fastEthernet 0/1
```

## 12. Practical Lab Exercises

### Exercise 1 — Display All Interface Statuses

```
show interfaces status
```

Identify connected, disconnected, and disabled ports.

### Exercise 2 — Inspect One Interface

```
show interfaces fastEthernet 0/1
```

Identify its:

- Operational state.
    
- MAC address.
    
- Speed.
    
- Duplex.
    
- Input and output statistics.
    

### Exercise 3 — Display Interface Errors

```
show interfaces counters errors
```

Identify whether any interfaces report errors.

### Exercise 4 — Display Interface Descriptions

```
show interfaces description
```

Check whether descriptions match your network documentation.

### Exercise 5 — Clear and Monitor Counters

```
clear counters fastEthernet 0/1
show interfaces fastEthernet 0/1
```

Generate some test traffic, then inspect the counters again.

### Exercise 6 — Save Configuration

Monitoring commands do not change the configuration. If you made configuration changes during troubleshooting, save them:

```
copy running-config startup-config
```

## 13. Command Reference

|Command|Purpose|
|---|---|
|`show interfaces status`|Display interface status, VLAN, speed and duplex|
|`show interfaces`|Display detailed interface information|
|`show interfaces fa0/1`|Inspect a specific interface|
|`show interfaces description`|Display interface descriptions|
|`show interfaces counters`|Display traffic counters|
|`show interfaces counters errors`|Display interface error counters|
|`show logging`|Display switch logs|
|`clear counters fa0/1`|Reset interface statistics|
|`show running-config interface fa0/1`|Display interface configuration|

## 14. Related Notes

- [[Configure Interface Description]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Configure Port Speed and Duplex]]
    
- [[Configure Port Security]]
    
- [[Configure Unused Ports]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Save and Backup Switch Configuration]]
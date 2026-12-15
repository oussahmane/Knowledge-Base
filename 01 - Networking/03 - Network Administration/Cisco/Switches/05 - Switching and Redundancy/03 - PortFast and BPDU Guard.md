# PortFast and BPDU Guard

## 1. Objective

Learn how to configure PortFast and BPDU Guard on Cisco Catalyst switches.

These two features improve network convergence and protect the Layer 2 network against accidental switching loops.

- **PortFast:** Allows an edge port to enter the forwarding state immediately.
    
- **BPDU Guard:** Disables a protected edge port if it receives a BPDU.
    

Both features are commonly used on access ports connected to end devices.

## 2. What Is PortFast?

PortFast is a Cisco STP feature designed for ports connected to end devices, such as:

- Desktop computers.
    
- Laptops.
    
- Printers.
    
- Servers.
    
- Other endpoint devices.
    

Normally, traditional STP passes through Listening and Learning states before forwarding traffic.

PortFast allows an edge port to transition directly to the Forwarding state when the link becomes active.

### Without PortFast

Traditional STP:

```
Blocking
   |
Listening
   |
Learning
   |
Forwarding
```

### With PortFast

```
Link Up
   |
Forwarding
```

**Important:** PortFast does not disable STP. It changes the behavior of an edge port to allow faster forwarding.

## 3. Enable PortFast on One Interface

Example: Enable PortFast on Fa0/1.

```
enable
configure terminal
interface fastEthernet 0/1
spanning-tree portfast
end
```

Verify:

```
show spanning-tree interface fastEthernet 0/1 detail
```

Look for information indicating that PortFast is enabled.

## 4. Enable PortFast on Multiple Interfaces

You can configure PortFast on a range of access ports.

Example: Enable PortFast on Fa0/1 through Fa0/12.

```
configure terminal
interface range fastEthernet 0/1 - 12
spanning-tree portfast
end
```

Verify:

```
show spanning-tree summary
```

Or inspect an individual interface:

```
show spanning-tree interface fastEthernet 0/1 detail
```

**Warning:** Only apply PortFast to ports connected to end devices. Do not enable it indiscriminately on switch-to-switch links.

## 5. Enable PortFast Globally for Access Ports

Cisco IOS supports a global default that enables PortFast on access ports.

```
configure terminal
spanning-tree portfast default
end
```

This applies PortFast to eligible access ports.

To disable the global default:

```
configure terminal
no spanning-tree portfast default
end
```

For a controlled lab, configuring PortFast explicitly on known endpoint interfaces is easier to audit.

## 6. What Is BPDU Guard?

BPDU Guard protects PortFast-enabled edge ports.

A BPDU (Bridge Protocol Data Unit) is a frame used by STP switches to exchange spanning-tree information.

If a BPDU is received on an interface protected by BPDU Guard, the switch places that interface into an error-disabled state.

This helps prevent an unauthorized or accidentally connected switch from participating in the spanning-tree topology through an edge port.

### How BPDU Guard Works

```
        End Device
             |
             |
        Switch Port
        PortFast
        BPDU Guard
             |
       BPDU received?
          /     \
        No       Yes
        |         |
    Forwarding  Err-disabled
```

## 7. Enable BPDU Guard on One Interface

Example: Enable BPDU Guard on Fa0/1.

```
configure terminal
interface fastEthernet 0/1
spanning-tree bpduguard enable
end
```

Verify:

```
show running-config interface fastEthernet 0/1
```

Check the interface:

```
show interfaces status
```

## 8. Enable BPDU Guard Globally

You can enable BPDU Guard globally for PortFast-enabled interfaces.

```
configure terminal
spanning-tree portfast bpduguard default
end
```

This is a useful approach when PortFast is configured on multiple edge ports.

To disable the global default:

```
configure terminal
no spanning-tree portfast bpduguard default
end
```

## 9. Complete PortFast and BPDU Guard Configuration

Example: Secure an administration PC port.

Requirements:

- Interface: Fa0/1.
    
- Description: PC_ADMIN_01.
    
- VLAN: 20.
    
- PortFast enabled.
    
- BPDU Guard enabled.
    

```
configure terminal

interface fastEthernet 0/1
description PC_ADMIN_01
switchport mode access
switchport access vlan 20
spanning-tree portfast
spanning-tree bpduguard enable

end
copy running-config startup-config
```

This configuration allows the endpoint port to enter forwarding quickly and protects it against unexpected BPDUs.

## 10. Recover an Err-Disabled Port

If BPDU Guard detects a BPDU, the interface can enter an error-disabled state.

First, inspect the interface:

```
show interfaces status
```

Check switch logs:

```
show logging
```

Investigate the connected device and remove the cause of the BPDU reception.

After resolving the problem, manually recover the port:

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
show spanning-tree interface fastEthernet 0/1 detail
```

**Important:** Do not simply re-enable the port without investigating why it received a BPDU.

## 11. Verify PortFast and BPDU Guard

Useful commands:

### Display STP Summary

```
show spanning-tree summary
```

### Display Interface STP Details

```
show spanning-tree interface fastEthernet 0/1 detail
```

### Display Interface Configuration

```
show running-config interface fastEthernet 0/1
```

### Display Interface Status

```
show interfaces status
```

### Display Switch Logs

```
show logging
```

## 12. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Port does not use PortFast|PortFast not configured|Configure `spanning-tree portfast`|
|Port enters err-disabled|BPDU received with BPDU Guard enabled|Investigate the connected device|
|Port remains disabled|BPDU source still connected|Resolve the cause before recovery|
|PortFast not applied globally|Interface is not an eligible access port|Check interface mode|
|Unexpected topology changes|Switching device connected to an edge port|Inspect physical connections|

## 13. Best Practices

- Enable PortFast on ports connected to end devices.
    
- Enable BPDU Guard on edge ports.
    
- Avoid enabling PortFast on ordinary switch-to-switch links.
    
- Never use BPDU Guard indiscriminately on trunk links.
    
- Investigate BPDU Guard violations before recovering ports.
    
- Document protected interfaces.
    
- Verify the configuration after applying changes.
    
- Keep STP enabled throughout the switched network.
    

## 14. Command Reference

|Command|Purpose|
|---|---|
|`spanning-tree portfast`|Enable PortFast on an interface|
|`no spanning-tree portfast`|Disable PortFast on an interface|
|`spanning-tree portfast default`|Enable global PortFast default|
|`spanning-tree bpduguard enable`|Enable BPDU Guard on an interface|
|`spanning-tree portfast bpduguard default`|Enable global BPDU Guard default|
|`no spanning-tree portfast bpduguard default`|Disable global BPDU Guard default|
|`show spanning-tree summary`|Display STP summary|
|`show spanning-tree interface fa0/1 detail`|Inspect interface STP details|
|`show interfaces status`|Display interface status|
|`show logging`|Display switch logs|
|`shutdown`|Administratively disable an interface|
|`no shutdown`|Administratively enable an interface|

## 15. Practical Lab Exercises

### Exercise 1 — Configure PortFast

```
configure terminal
interface fastEthernet 0/1
spanning-tree portfast
end
```

### Exercise 2 — Configure BPDU Guard

```
configure terminal
interface fastEthernet 0/1
spanning-tree bpduguard enable
end
```

### Exercise 3 — Verify Configuration

```
show spanning-tree interface fastEthernet 0/1 detail
show running-config interface fastEthernet 0/1
```

### Exercise 4 — Enable Both Features on an Access Port

```
configure terminal
interface fastEthernet 0/2
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable
end
```

### Exercise 5 — Save Configuration

```
copy running-config startup-config
```

## 16. Related Notes

- [[Configure Spanning Tree Protocol]]
    
- [[Configure Root Bridge]]
    
- [[Configure Trunk Ports]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Port Security]]
    
- [[Configure Unused Ports]]
    
- [[Enable and Disable Switch Ports]]
    
- [[Interface Status and Statistics]]
    
- [[Save and Backup Switch Configuration]]
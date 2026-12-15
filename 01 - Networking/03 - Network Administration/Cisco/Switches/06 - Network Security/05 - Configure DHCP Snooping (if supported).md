# Configure DHCP Snooping (if supported)

## 1. Overview

DHCP Snooping is a Layer 2 security feature that protects a network against rogue DHCP servers.

A rogue DHCP server can distribute incorrect network settings, such as:

- A malicious default gateway.
    
- An unauthorized DNS server.
    
- Incorrect IP addresses.
    
- Invalid network configuration.
    

DHCP Snooping classifies switch interfaces into two categories:

|Port type|Description|
|---|---|
|Trusted|Receives DHCP server messages from an authorized DHCP server or trusted network path.|
|Untrusted|Normally connects to clients and cannot send unauthorized DHCP server messages into the network.|

**Main objective:** Allow DHCP server responses only through trusted interfaces.

## 2. Verify DHCP Snooping Support

Before configuring DHCP Snooping, check whether the switch supports the feature.

Display the switch model and IOS version:

```
show version
```

Check the available command:

```
configure terminal
ip dhcp snooping ?
```

Exit configuration mode:

```
end
```

Check the current DHCP Snooping status:

```
show ip dhcp snooping
```

The Cisco Catalyst 2960-Plus configuration guide for IOS 15.2(4)E documents DHCP Snooping configuration. Your WS-C2960+48PST-L running IOS 15.2(4)E8 is from this switch family. If a command is rejected, check the available syntax with `?`.

## 3. Understand Trusted and Untrusted Ports

Example network:

```
              DHCP Server
                   |
                   |
              Gi0/1 (Trusted)
                   |
              +----------+
              |   SW1    |
              +----------+
                |      |
                |      |
             Fa0/1   Fa0/2
             Client  Client
             VLAN20  VLAN30
           Untrusted Untrusted
```

- Gi0/1: Trusted because it connects toward the legitimate DHCP server.
    
- Fa0/1: Untrusted because it connects to a client.
    
- Fa0/2: Untrusted because it connects to a client.
    

**Important:** Do not configure every trunk as trusted automatically. Trust only interfaces through which legitimate DHCP server messages are expected.

## 4. Enable DHCP Snooping Globally

Enter global configuration mode:

```
enable
configure terminal
```

Enable DHCP Snooping:

```
ip dhcp snooping
```

This enables the feature globally, but it is not yet active on individual VLANs.

## 5. Enable DHCP Snooping on VLANs

DHCP Snooping must also be enabled on the VLANs you want to protect.

For this example, enable it on the client VLANs:

```
ip dhcp snooping vlan 20,30,40,50,60
```

You can also enable it on a range:

```
ip dhcp snooping vlan 20-60
```

However, a range enables the feature on every VLAN in that range, including VLANs you might not intend to protect.

**For your VLAN design:**

|VLAN|Name|Suggested treatment|
|---|---|---|
|10|MANAGEMENT|Enable if DHCP is used by management clients|
|20|ADMIN|Enable if clients use DHCP|
|30|IT|Enable if clients use DHCP|
|40|SERVERS|Enable if servers use DHCP|
|50|GUEST|Enable if clients use DHCP|
|60|PRINTERS|Enable if printers use DHCP|
|99|NET-MGMT|Enable if management devices use DHCP|
|999|NATIVE|Normally leave disabled|

Choose only the VLANs that actually use DHCP and that you intend to protect.

## 6. Configure Trusted Interfaces

Identify the interface connected toward the legitimate DHCP server.

For example, if the DHCP server is reachable through GigabitEthernet0/1:

```
interface gigabitEthernet 0/1
ip dhcp snooping trust
exit
```

If the DHCP server is connected through another switch, configure the appropriate uplink toward that trusted network.

**Important:**

- Trust the correct upstream interface.
    
- Do not trust ordinary user access ports.
    
- If multiple legitimate DHCP server paths exist, configure each appropriate interface.
    
- Ensure that DHCP server responses can reach the switch through trusted interfaces.
    

All interfaces are untrusted by default.

## 7. Configure DHCP Rate Limiting (Optional)

You can limit the number of DHCP packets received on an untrusted interface.

Example: Limit DHCP packets on Fa0/1 to 15 per second.

```
interface fastEthernet 0/1
ip dhcp snooping limit rate 15
exit
```

This can help protect against DHCP flooding.

Apply rate limits carefully. An excessively low limit can interfere with legitimate DHCP activity, especially when many clients connect simultaneously.

## 8. Complete Configuration Example

This example assumes:

- VLANs 20, 30, 40, 50 and 60 use DHCP.
    
- Gi0/1 is the verified uplink toward the legitimate DHCP server.
    
- Fa0/1 through Fa0/36 are client-facing access ports.
    

```
enable
configure terminal

! Enable DHCP Snooping globally
ip dhcp snooping

! Enable DHCP Snooping on client VLANs
ip dhcp snooping vlan 20,30,40,50,60

! Configure trusted uplink
interface gigabitEthernet 0/1
ip dhcp snooping trust
exit

! Configure client-facing ports as untrusted
interface range fastEthernet 0/1 - 36
no ip dhcp snooping trust
exit

! Optional DHCP rate limit
interface fastEthernet 0/1
ip dhcp snooping limit rate 15
exit

end
copy running-config startup-config
```

> Adapt the interface assignments to your actual topology. Do not copy the example blindly if Gi0/1 is not your DHCP server path or if some listed ports have another role.

## 9. Verify DHCP Snooping

### Display DHCP Snooping configuration

```
show ip dhcp snooping
```

Check:

- Whether DHCP Snooping is enabled globally.
    
- Which VLANs are protected.
    
- Which interfaces are trusted.
    
- Whether rate limits are configured.
    

### Display DHCP Snooping bindings

```
show ip dhcp snooping binding
```

The binding table can display information such as:

- Client MAC address.
    
- Assigned IP address.
    
- VLAN.
    
- Interface.
    
- Lease time.
    

Bindings are learned through DHCP activity. An empty table does not necessarily indicate a configuration failure if no clients have completed DHCP exchanges.

### Display interface status

```
show interfaces status
```

### Verify VLANs

```
show vlan brief
```

### Check the running configuration

```
show running-config
```

## 10. Test DHCP Snooping

Perform a controlled test using a client connected to an untrusted access port.

1. Connect a client to VLAN 20.
    
2. Configure the client to obtain an IP address automatically.
    
3. Renew its DHCP lease.
    
4. Verify that it receives an address from the legitimate DHCP server.
    
5. Check the DHCP Snooping binding table.
    

On a Linux client, renew DHCP using the network manager or DHCP client configured on that machine.

On the switch:

```
show ip dhcp snooping
show ip dhcp snooping binding
```

A successful DHCP exchange should create a binding entry for the client.

Do not introduce an unauthorized DHCP server into a production network for testing. Use an isolated lab.

## 11. DHCP Snooping and Option 82

DHCP Option 82 is called the DHCP Relay Agent Information Option.

It allows network devices to add information about the client's network attachment, such as:

- Circuit ID.
    
- Remote ID.
    

On the documented Catalyst 2960 configuration, DHCP Snooping Information Option is enabled by default.

Check the configuration:

```
show running-config
```

If the switch is part of an aggregation network receiving DHCP packets with Option 82 from another edge switch, additional configuration may be necessary.

For example:

```
ip dhcp snooping information option allow-untrusted
```

Use this only when the network design requires it. It is not a general-purpose command for ordinary client access ports.

## 12. Troubleshooting

|Problem|Possible cause|Solution|
|---|---|---|
|Clients do not receive IP addresses|Legitimate DHCP server path is untrusted|Verify the trusted interface|
|DHCP Snooping is inactive|VLAN not enabled for snooping|Configure `ip dhcp snooping vlan`|
|No bindings appear|No successful DHCP exchanges|Renew a client lease and check connectivity|
|DHCP requests are dropped|Incorrect trust configuration or Option 82 handling|Inspect trusted interfaces and Option 82 settings|
|DHCP packets are rate-limited|Rate limit is too restrictive|Review the configured limit|
|Command is rejected|Unsupported command or syntax|Check `?` and the switch IOS documentation|

Useful commands:

```
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
show running-config
show interfaces status
show vlan brief
```

## 13. Disable DHCP Snooping

To disable DHCP Snooping on a particular VLAN:

```
configure terminal
no ip dhcp snooping vlan 20
end
```

To disable it globally:

```
configure terminal
no ip dhcp snooping
end
```

To remove trust from an interface:

```
configure terminal
interface gigabitEthernet 0/1
no ip dhcp snooping trust
end
```

Only make these changes when you understand the impact on DHCP traffic.

## 14. Best Practices

- Enable DHCP Snooping on VLANs that use DHCP.
    
- Keep client-facing ports untrusted.
    
- Trust only verified DHCP server paths.
    
- Do not trust all trunk interfaces automatically.
    
- Configure rate limits carefully.
    
- Verify DHCP Snooping bindings after client leases are obtained.
    
- Test changes in a lab before applying them to production.
    
- Keep a backup of the switch configuration.
    

## Related Notes

- [[Create and Name VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Port Security]]
    
- [[Disable Unused Ports]]
    
- [[Verify VLAN Configuration]]
    
- [[Save and Backup Switch Configuration]]
    

## Cisco Documentation

- [Catalyst 2960-Plus and 2960-C IOS 15.2(4)E Configuration Guide — Configuring DHCP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/configurationguide/b_1524e_consolidated_2960p_2960c_cg/m_1522e_sec_dhcp_2960_cg.html)
    
- [Catalyst 2960 IOS 15.2(4)E Command Reference](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_4_e/command/reference/cr_2960/cli1.html)
# Configure Interface Description

## 1. Objective

Learn how to configure descriptions on Cisco switch interfaces.

Interface descriptions help identify the purpose of each port, connected device, department, or network connection.

They make network administration, troubleshooting, and documentation easier.

## 2. Why Use Interface Descriptions?

Descriptions help administrators:

- Identify connected devices.
    
- Identify connections between switches.
    
- Document VLAN or department assignments.
    
- Troubleshoot network connectivity.
    
- Understand the physical network topology.
    

Example:

|Interface|Description|
|---|---|
|Fa0/1|PC_ADMIN_01|
|Fa0/13|PC_IT_01|
|Fa0/25|SERVER_01|
|Gi0/1|TRUNK_TO_SW2|

## 3. Configure a Description on One Interface

Enter privileged EXEC mode:

```
enable
```

Enter global configuration mode:

```
configure terminal
```

Select an interface:

```
interface fastEthernet 0/1
```

Configure its description:

```
description PC_ADMIN_01
```

Exit configuration mode:

```
end
```

Save the configuration:

```
copy running-config startup-config
```

## 4. Configure Descriptions on Multiple Interfaces

You can configure descriptions individually or use interface ranges when the same description is appropriate for all selected ports.

Example for Fa0/1 through Fa0/4:

```
configure terminal
interface range fastEthernet 0/1 - 4
description ADMIN_DEPARTMENT
end
```

**Important:** An interface range applies the same description to every selected interface. Use individual descriptions when ports connect to different devices.

## 5. Configure Descriptions for Different Interfaces

Example for your lab:

```
configure terminal

interface fastEthernet 0/1
description PC_ADMIN_01
exit

interface fastEthernet 0/13
description PC_IT_01
exit

interface fastEthernet 0/25
description SERVER_01
exit

interface gigabitEthernet 0/1
description TRUNK_TO_SW2
exit

end
copy running-config startup-config
```

Adapt the interface numbers and descriptions to your actual connections.

## 6. Verify Interface Descriptions

Display interface status and descriptions:

```
show interfaces description
```

Example output:

```
Interface       Status         Protocol Description
Fa0/1           up             up       PC_ADMIN_01
Fa0/13          up             up       PC_IT_01
Fa0/25          up             up       SERVER_01
Gi0/1           up             up       TRUNK_TO_SW2
```

Display descriptions and interface status:

```
show interfaces status
```

Check the configuration of a specific interface:

```
show running-config interface fastEthernet 0/1
```

## 7. Modify an Interface Description

To change an existing description:

```
configure terminal
interface fastEthernet 0/1
description PC_ADMIN_02
end
```

The new description replaces the previous one.

## 8. Remove an Interface Description

To remove a description:

```
configure terminal
interface fastEthernet 0/1
no description
end
```

Verify:

```
show interfaces description
```

## 9. Best Practices

- Use clear and meaningful descriptions.
    
- Include the connected device or destination.
    
- Use consistent naming conventions.
    
- Identify trunk links with the neighboring switch name.
    
- Update descriptions whenever physical connections change.
    
- Avoid unnecessary or ambiguous descriptions.
    
- Keep interface descriptions consistent with your network documentation.
    

### Suggested Naming Convention

|Connection|Example Description|
|---|---|
|Administration PC|PC_ADMIN_01|
|IT workstation|PC_IT_01|
|Human Resources PC|PC_RH_01|
|Finance PC|PC_FN_01|
|Server|SERVER_01|
|Printer|PRINTER_01|
|Guest access|GUEST_PORT|
|Switch uplink|TRUNK_TO_SW2|
|Router connection|UPLINK_TO_ROUTER|

## 10. Command Reference

|Command|Purpose|
|---|---|
|`interface fastEthernet 0/1`|Select an interface|
|`description PC_ADMIN_01`|Configure a description|
|`no description`|Remove a description|
|`interface range fa0/1 - 4`|Select multiple interfaces|
|`show interfaces description`|Display descriptions|
|`show interfaces status`|Display port status and descriptions|
|`show running-config interface fa0/1`|Display interface configuration|
|`copy running-config startup-config`|Save configuration|

## 11. Related Notes

- [[Connect to Cisco Switch Using Arch Linux]]
    
- [[Cisco Switch Initial Setup]]
    
- [[Configure Hostname]]
    
- [[Configure Enable Secret and Console Password]]
    
- [[Assign Access Ports to VLANs]]
    
- [[Configure Trunk Ports]]
    
- [[Save and Backup Switch Configuration]]
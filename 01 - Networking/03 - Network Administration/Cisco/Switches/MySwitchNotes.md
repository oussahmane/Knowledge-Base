--------------------------------
# print cisco switch information :
01- to show switch information => "show version"

--------------------------------
# enter priveleged exec mode :
01- type => "enable"
02- show current configuration => "show running-config"
03- show vlans informations => "show vlan brief"

---------------------------------
# reset cisco switch :
01- enter privileged exec mode => "enable"
02- erase startup config => "write erase" or "erase startup-config"
03- delete vlan database => "delete flash:vlan.dat"
04- reload the switch => "reload"
05- if asked to save configuration type => "no" 
06- verify the switch reset after reboot :
07- enter privileged exec mode => "enable"
08- verify running config => "show running-config"
09- verify vlans => "show vlan brief"
10- vefity startup config => "show startup-config"

----------------------------------
# basic cisco switch configuration :
## enter global configuration mode :
01- enter privileged exec mode => "enable"
02- enter global configuration mode => "configure terminal"
## basic identity and security (in configure terminal)
01- change switch name => "hostname SW1"
02- desable ip domain lookup "no ip domain-lookup"
03- set password => "enable secret Class123!"
04- set password encryption => "service password-encryption"
## configure the console
01- enter console line configuration mode => "line console 0"
02- set password for console access => "password Console123"
03- enable password authentication => "login"
04- enable logging synchronous to avoid messages intrupssion => "logging synchronous"
05- configure console session timeout => "exec-timeout 10 0", we can type "exec-timeout 0 0" for no timeout (not recommended)
06- exit console line configuration mode => "exit"


----------------------------------
# configure SSH remote access
01- configure domain name for SSH => "ip domain-name lab.local"
02- create an admin user with full privileges and encrypted password => "username admin privilege 15 secret Admin123!
03- Generate RSA keys required for SSH => "crypto key generate rsa"
04- when prompt for the modulus, enter => "2048"
05- enable SSH version 2 => "ip ssh version 2"
06- configures remote access lines (0-15) => "line vty 0 15"
07- uses the local username database for autentication => "login local"
08- allows SSH connections only (disables Telnet) => "transport input ssh"
09- disconnects idle sessions after 10 minutes => "exec-timeout 10 0"
10- return to global configuration mode => "exit"
11- save the configuration => "end" then "copy running-config startup-config"



----------------------------------
# configure management VLAN :
01- enter vlan number => "vlan 10"
02- enter vlan name => "name MANAGEMENT"
03- return to configuration mode => "exit"
# configure the switch management interface :
01- select the vlan => "interface vlan 10"
02- set ip address for the vlan => "ip address 192.168.10.2 255.255.255.0" 
03- activate the interface => "no shutdown"
04- return to global configuration mode => "exit"

---------------------------------
# configure the management PC access port :
01- select the interface => "interface fastEthernet 0/1"
02- set interface description => "description MANAGEMENT-PC"
03- configure port as access mode => "switchport mode access"
04- assign port to management VLAN => "switchport access vlan 10"
05- enable PortFast for faster STP convergence => "spanning-tree portfast"
06- enable BPDU Guard to protect against unauthorized switches => "spanning-tree bpduguard enable"
07- activate the interface => "no shutdown"
08- return to global configuration mode => "exit"

### configure a range of management PC access ports :
01- select a range of interfaces => "interface range fastEthernet 0/1-10"
02- set interface description => "description MANAGEMENT-PC"
03- configure ports as access mode => "switchport mode access"
04- assign ports to management VLAN => "switchport access vlan 10"
05- enable PortFast => "spanning-tree portfast"
06- enable BPDU Guard => "spanning-tree bpduguard enable"
07- activate all interfaces => "no shutdown"
08- return to global configuration mode => "exit"

----------------------------------
# configure the Message of the Day (MOTD) banner :
01- configure a login warning message => "banner motd #"
02- enter the warning message between delimiters (#) => "AUTHORIZED ACCESS ONLY"
03- finish the banner with the closing delimiter => "#"

----------------------------------
# set the default geteway :
01- enter mode privilged exec => "enable"
02- enter mode global configuration => "configure terminal"
03- set the default-gateway address => "ip default-geteway 192.168.10.1"

--------------------------------
# save configuration :
01- exit to preveleged exec mode => "end"
02- save the running config => "copy running-config startup-config"








---------------------------------------------------------



Use these commands on your Cisco Catalyst 2960 switch (`SwLab#`) to verify your entire configuration before moving to FortiGate.

## **1. General switch information**

```
show version
show running-config
show startup-config
show ip interface brief
show interfaces status
show inventory
```

## **2. VLAN configuration**

```
show vlan brief
show vlan
show interfaces switchport
```

To inspect a specific VLAN:

```
show vlan id 10
show vlan id 20
show vlan id 30
show vlan id 40
```

## **3. Trunk configuration**

```
show interfaces trunk
show interfaces fa0/24 switchport
show interfaces gigabitEthernet 0/1 switchport
```

Check:

- Trunk mode.
    
- Encapsulation (if supported).
    
- Allowed VLANs.
    
- Native VLAN.
    
- VLANs active on trunk.
    

## **4. SSH configuration**

```
show ip ssh
show crypto key mypubkey rsa
show running-config | section line vty
show running-config | include username
show running-config | include ip domain
show running-config | include transport
show running-config | include login
```

Check:

- SSH version.
    
- RSA keys.
    
- Local username.
    
- Domain name.
    
- VTY authentication.
    
- SSH-only access (no Telnet).
    

## **5. Management interface**

```
show ip interface brief
show running-config | section interface Vlan
show running-config | include ip default-gateway
show interfaces vlan 1
```

Check management IP, subnet mask, interface status and default gateway.

## **6. Port security and access ports**

```
show port-security
show port-security address
show port-security interface fa0/1
show interfaces status
show interfaces switchport
```

## **7. Spanning Tree Protocol (STP)**

```
show spanning-tree
show spanning-tree summary
show spanning-tree root
show spanning-tree vlan 10
```

## **8. HTTP / HTTPS management**

```
show running-config | include ip http
show ip http server status
```

Check whether HTTP and HTTPS services are enabled.

## **9. Hostname, passwords and security**

```
show running-config | include hostname
show running-config | include enable
show running-config | include service password
show running-config | include banner
show running-config | section line console
show running-config | section line vty
```

Note: Passwords configured with encryption or hashing will not necessarily appear in readable form.

## **10. Configuration verification checklist**

Use this checklist before moving to FortiGate:

- Hostname configured (`SwLab`)
    
- Enable secret configured
    
- Console password configured
    
- VTY access secured
    
- SSH enabled (preferably version 2)
    
- RSA keys generated
    
- Local username configured
    
- VLANs created and named
    
- Access ports assigned to correct VLANs
    
- Trunk ports configured
    
- Allowed VLANs verified on trunks
    
- Management IP configured
    
- Default gateway configured
    
- STP operational
    
- HTTP/HTTPS status checked
    
- Configuration saved
    

**Final command:**

```
show running-config
```

And verify that your configuration is saved:

```
show startup-config
```

**My recommendation:** Run these commands and send me the outputs, especially `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip ssh`, and `show running-config`.

I'll audit your switch configuration and identify anything missing or incorrectly configured before we start the FortiGate configuration.
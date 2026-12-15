# Configure a Cisco Switch Using Arch Linux

## 1. Connect to the Cisco Switch

### Step 1 – Connect the console cable

Connect the USB-to-Serial console cable (USB-A to RJ45 or USB-to-USB console cable) to your Arch Linux device and the Cisco switch's Console port.

### Step 2 – Identify the USB serial device

Open a terminal and run:

```
ls /dev/ttyUSB*
```

Example output:

```
/dev/ttyUSB0
```

The device is usually `/dev/ttyUSB0` or `/dev/ttyACM0`, depending on the USB console adapter.

If nothing appears, check the kernel messages:

```
sudo dmesg | tail -30
```

You can also list serial devices:

```
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

### Step 3 – Install a serial terminal application

Install Minicom:

```
sudo pacman -S minicom
```

Alternatively, you can use Picocom:

```
sudo pacman -S picocom
```

### Step 4 – Configure serial communication

Cisco console default serial settings:

|Parameter|Value|
|---|---|
|Baud rate|9600|
|Data bits|8|
|Parity|None|
|Stop bits|1|
|Flow control|None|

Connect using Minicom:

```
sudo minicom -D /dev/ttyUSB0 -b 9600
```

Or Picocom:

```
sudo picocom -b 9600 --flow n /dev/ttyUSB0
```

Press `Enter` to activate the console session.

If prompted with the initial configuration dialog, answer:

```
Would you like to enter the initial configuration dialog? [yes/no]: no
```

You should now see the Cisco CLI.

---

## 2. Understand Cisco CLI Modes

Cisco IOS has several command-line modes.

|Mode|Prompt|Purpose|
|---|---|---|
|User EXEC|`Switch>`|Basic monitoring|
|Privileged EXEC|`Switch#`|Administrative commands|
|Global Configuration|`Switch(config)#`|Global settings|
|Interface Configuration|`Switch(config-if)#`|Configure interfaces|
|VLAN Configuration|`Switch(config-vlan)#`|Configure VLANs|

### Enter privileged EXEC mode

```
enable
```

### Enter global configuration mode

```
configure terminal
```

### Return to privileged EXEC mode

```
end
```

Or use:

```
exit
```

to move back one configuration level.

---

## 3. Basic Switch Configuration

### Step 1 – Change the hostname

```
configure terminal
hostname SW1
```

### Step 2 – Disable DNS lookup

Prevent IOS from interpreting incorrect commands as hostnames:

```
no ip domain-lookup
```

### Step 3 – Configure an enable secret

```
enable secret YourStrongPassword
```

### Step 4 – Configure console password

```
line console 0
password YourConsolePassword
login
logging synchronous
exit
```

### Step 5 – Configure terminal access

```
line vty 0 15
password YourVTYPassword
login
logging synchronous
exit
```

_Note: VTY line numbers depend on the switch model._

---

## 4. Configure VLANs

### Step 1 – Create VLANs

Example VLAN structure:

|VLAN ID|Name|Purpose|
|---|---|---|
|10|MANAGEMENT|Management network|
|20|ADMIN|Administration|
|30|IT|IT department|
|40|SERVERS|Servers|
|50|GUEST|Guest network|
|60|PRINTERS|Printers|
|99|NET-MGMT|Network management|
|999|NATIVE|Native VLAN|

Create the VLANs:

```
configure terminal

vlan 10
name MANAGEMENT
exit

vlan 20
name ADMIN
exit

vlan 30
name IT
exit

vlan 40
name SERVERS
exit

vlan 50
name GUEST
exit

vlan 60
name PRINTERS
exit

vlan 99
name NET-MGMT
exit

vlan 999
name NATIVE
exit
```

### Step 2 – Verify VLANs

```
show vlan brief
```

---

## 5. Configure Access Ports

Access ports connect end devices such as computers, printers, and servers.

Example: Assign FastEthernet 0/1 to VLAN 20.

```
configure terminal

interface fastethernet 0/1
switchport mode access
switchport access vlan 20
no shutdown
exit
```

Configure multiple ports simultaneously:

```
interface range fastethernet 0/1-10
switchport mode access
switchport access vlan 20
no shutdown
exit
```

Verify:

```
show interfaces status
show vlan brief
```

---

## 6. Configure Trunk Ports

Trunk ports carry traffic from multiple VLANs between switches or between a switch and a router.

Example: Configure GigabitEthernet 0/1 as a trunk.

```
configure terminal

interface gigabitethernet 0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,50,60,99,999
no shutdown
exit
```

Verify trunk configuration:

```
show interfaces trunk
```

Check the interface configuration:

```
show running-config interface gigabitethernet 0/1
```

_Note: Some Cisco models require_ `_switchport trunk encapsulation dot1q_` _before enabling trunk mode. Other models support 802.1Q only and do not have this command._

---

## 7. Configure Spanning Tree Protocol (STP)

STP prevents Layer 2 switching loops.

Check STP:

```
show spanning-tree
```

Check a specific VLAN:

```
show spanning-tree vlan 10
```

Check a specific interface:

```
show spanning-tree interface fastethernet 0/1 detail
```

Enable PortFast on end-device access ports:

```
interface range fastethernet 0/1-10
spanning-tree portfast
exit
```

Enable BPDU Guard on end-device access ports:

```
interface range fastethernet 0/1-10
spanning-tree bpduguard enable
exit
```

---

## 8. Configure Switch Management IP

For a Layer 2 switch, configure a management SVI:

```
configure terminal

interface vlan 99
ip address 192.168.99.2 255.255.255.0
no shutdown
exit
```

Configure the default gateway:

```
ip default-gateway 192.168.99.1
```

Verify:

```
show ip interface brief
```

_The management VLAN must be active and have an operational path through the switch for the SVI to become up/up._

---

## 9. Configure SSH Remote Access

### Step 1 – Configure the domain name

```
configure terminal
ip domain-name lab.local
```

### Step 2 – Create a local user

```
username admin privilege 15 secret YourStrongPassword
```

### Step 3 – Generate RSA keys

```
crypto key generate rsa modulus 2048
```

### Step 4 – Enable SSH version 2

```
ip ssh version 2
```

### Step 5 – Configure VTY lines

```
line vty 0 15
login local
transport input ssh
exit
```

### Step 6 – Test SSH from Arch Linux

```
ssh admin@192.168.99.2
```

---

## 10. Verify Switch Configuration

Useful Cisco IOS commands:

|Command|Description|
|---|---|
|`show running-config`|Display current configuration|
|`show startup-config`|Display saved configuration|
|`show vlan brief`|Display VLANs|
|`show interfaces status`|Display port status|
|`show interfaces trunk`|Display trunk ports|
|`show ip interface brief`|Display IP interfaces|
|`show spanning-tree`|Display STP information|
|`show mac address-table`|Display MAC address table|
|`show cdp neighbors`|Display connected Cisco devices|
|`show version`|Display IOS and hardware information|

---

## 11. Save the Configuration

Save the running configuration to startup configuration:

```
copy running-config startup-config
```

Or:

```
write memory
```

Verify:

```
show startup-config
```

---

## 12. Disconnect from the Switch

To exit Minicom:

```
Ctrl + A
X
```

Confirm exit when prompted.

For Picocom:

```
Ctrl + A
Ctrl + X
```

Your Cisco switch configuration session is now complete.

---

## 13. Troubleshooting

|Problem|Possible solution|
|---|---|
|`/dev/ttyUSB0` not found|Check USB connection and run `dmesg`|
|Permission denied|Check serial device permissions|
|Blank terminal|Press Enter and verify baud rate|
|Garbled characters|Verify serial settings (9600 8N1)|
|SSH connection refused|Check SSH configuration and VTY settings|
|VLAN interface down|Verify VLAN existence and active ports|
|Trunk not working|Check trunk mode, allowed VLANs and native VLAN|
|Cannot ping management IP|Check SVI status, VLAN, IP and gateway|

### Serial port permissions

Check the device permissions:

```
ls -l /dev/ttyUSB0
```

Check your groups:

```
groups
```

On Arch Linux, serial devices commonly belong to the `uucp` group.

Add your user to the group:

```
sudo usermod -aG uucp $USER
```

Log out and log back in for the change to take effect.

---

## 14. Quick Reference – Complete Workflow

1. Connect USB console cable.
    
2. Identify serial device with `ls /dev/ttyUSB*`.
    
3. Install Minicom or Picocom.
    
4. Connect using 9600 baud, 8N1, no flow control.
    
5. Enter privileged EXEC mode using `enable`.
    
6. Enter configuration mode using `configure terminal`.
    
7. Configure hostname and basic security.
    
8. Create VLANs.
    
9. Assign access ports.
    
10. Configure trunk ports.
    
11. Configure STP.
    
12. Configure management IP.
    
13. Enable SSH.
    
14. Verify configuration.
    
15. Save configuration using `copy running-config startup-config`.
    
16. Exit the serial terminal.
    

**End of documentation.**
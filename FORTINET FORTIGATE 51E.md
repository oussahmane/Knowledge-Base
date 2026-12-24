
**connect to the firewal cli :**
- $ lsusb
- $ sudo dmesg | grep -i tty
- $ sudo picocom -b 9600 /dev/ttyUSB0
- use crudentials
	- user : admin
	- pass : Passw0rd@3.0


**inspect system interface** :
- show system interface


**connect to firewal using wan1 port**
- firewall configuration :
	config system interface
	    edit "wan1"
	        set ip 192.168.2.99 255.255.255.0
	        set mode static
	        set allowaccess ping https ssh
	        set status up
	    next
	end
	
- pc configuration :
	sudo ip link set enp1s0 up
	sudo ip addr flush dev enp1s0
	sudo ip addr add 192.168.2.10/24 dev enp1s0

- test connectivity :
	ping -c 4 192.168.2.99










- creating vlans :

config system interface

    edit "VLAN10-MGMT"
        set vdom "root"
        set interface "wan1"
        set vlanid 10
        set ip 192.168.10.1 255.255.255.0
        set allowaccess ping https ssh
        set role lan
    next

    edit "VLAN20-EMPLOYEES"
        set vdom "root"
        set interface "wan1"
        set vlanid 20
        set ip 192.168.20.1 255.255.255.0
        set role lan
    next

    edit "VLAN30-GUESTS"
        set vdom "root"
        set interface "wan1"
        set vlanid 30
        set ip 192.168.30.1 255.255.255.0
        set role lan
    next

end
















- 













**connect to the switch cli :**
- $ lsusb
- $ sudo dmesg | grep -i tty
- $ sudo picocom -b 9600 /dev/ttyUSB0
- use crudentials
	- user : admin
	- pass : Passw0rd@3.0



name = SwLab
privileged exec password = dz!t2027
line console password = dz!tC0ns0l3
full privileged admin for ssh crudentials
user = admin
pass = Dz!t4dm1n
ip address = 192.168.10.2/24
ssh key = IOS Keys in SECSH format(ssh-rsa, base64 encoded): TP-self-signed-1687591296
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQC/UCESYCy4eiPiGMoW1OWaavRUcQ4TAL5UR9Uwvf9M
Dtvvz9vh6i4B8Cs7JH8cicaDe3bzGlssB2VW+LJdXRNaxckLml/G/VRmrPJ/vFlJ1NIb5ua9fnOz1tno
GTcPsliyvMEWRsXcgLKJxbazIjVIG2DJiAgvLJwwWSC01pzi1w==  


connection to ssh command = ssh -o KexAlgorithms=+diffie-hellman-group14-sha1 \
    -o HostKeyAlgorithms=+ssh-rsa \
    admin@192.168.10.2











- VLAN 10: Fa0/1–9
    
- VLAN 20: Fa0/10–23
    
- VLAN 30: Fa0/24–48
    
- Gi0/3: configured as an 802.1Q trunk allowing VLANs 10, 20 and 30.
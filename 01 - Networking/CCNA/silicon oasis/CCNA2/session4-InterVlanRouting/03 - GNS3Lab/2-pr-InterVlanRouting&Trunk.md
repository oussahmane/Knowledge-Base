
pratique :
----------------------


- objective :
    - we want to create a simple lan that contain :
	    - one router
	    - two switch
	    - two pc
	    - two vlans, each pc to a defferent vlan

	- set intervlan routing between pc1 and pc2

	- ping between two pc

second methode :
------------------------------------------------
GNS3 Project :
------------------------------------------------

        
- configuration :
    
    - configuring interface :
        
        - switch configuration :
            - configuring interface e0/1 :
	            - $ enable
	            - $ conf t
	            - $ int e0/1
	            - $ switchport mode access
	            - $ switchport access vlan 10
	        - configuring interface e0/2 :
		        - $ int e0/2
		        - $ switchport mode access
		        - $ switchport vlan 20
		    - configuring interface e0/0
			    - $ int e0/0
			    - $ switchport trunk encapsulation dot1q
			    - $ switchport mode trunk
		- router configuration :
            - configuratio interface e0/0 :
	            - $ enable
	            - $ conf t
	            - $ no sh
	            - $ int e0/0.10
	            - $ encapsulation dot1Q 10
	            - $ ip address 192.168.10.1  255.255.255.0
	            - $ no sh
	            - $ int e0/0.20
	            - $ encapsulation dot1Q 20
	            - $ ip address 192.168.20.1 255.255.255.0
	            - $ no sh
	        - configuring vlan native (vlan 1) :
		        - $ int e0/0.1
		        - $ encapsulation dot1Q 1 native
		        - $ ip address 192.168.1.1 255.255.255.0

	    - pc1 configuration :
		    - ip address : 192.168.10.10
		    - subnet mask : 255.255.255.0
		    - default getaway : 192.168.10.1
	    - pc2 configuration :
		    - ip address : 192.168.20.10
		    - subnet mask : 255.255.255.0
		    - default getaway : 192.168.20.1



second methode :
------------------------------------------------
GNS3 Project :
------------------------------------------------

        
- configuration :
    
    - configuring interface :
        
        - switch configuration :
            - configuring interface e0/1 :
	            - $ enable
	            - $ conf t
	            - $ int e0/1
	            - $ switchport mode access
	            - $ switchport access vlan 10
	        - configuring interface e0/2 :
		        - $ int e0/2
		        - $ switchport mode access
		        - $ switchport vlan 20
		    - configuring the SVIs :
			    - configuring vlan 10 SVI :
				    - $ int vlan 10
				    - $ int vlan 10
				    - $ ip address 192.168.10.1 255.255.255.0
				    - $ no sh
				- configuring vlan 20 SVI :
					- $ ip address 192.168.10.1 255.255.255.0
				    - $ no sh
				    - $ int vlan 20
				    - $ ip address 192.168.20.1 255.255.255.0
				    - $ no sh
				    - $ exit
				- activating switch routing using SVIs :
					- $ ip routing

	    - pc1 configuration :
		    - ip address : 192.168.10.10
		    - subnet mask : 255.255.255.0
		    - default getaway : 192.168.10.1
	    - pc2 configuration :
		    - ip address : 192.168.20.10
		    - subnet mask : 255.255.255.0
		    - default getaway : 192.168.20.1
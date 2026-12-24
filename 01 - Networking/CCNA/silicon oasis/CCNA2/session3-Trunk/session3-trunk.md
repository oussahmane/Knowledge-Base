
theorique :
-------------------------

        
- observations :
    
    - all PCs are in the same default VLAN 1
        
    - we can use more than 2 switches in trunking
        
    - trunking adds a tag to Ethernet frames called 802.1Q tagging, by inserting a VLAN ID into the frame based on the VLAN it belongs to
        
    - frames belonging to VLANs are tagged when passing through a trunk interface, except frames belonging to the native VLAN, which are untagged by default
        
    - for security, we should change the default native VLAN (VLAN 1) to an unused VLAN
        
    - The IEEE 802.1Q VLAN tag is inserted into the Ethernet frame at the Data Link layer (Layer 2), between the Source MAC Address and the EtherType/Length field, so 802.1Q tagging operates at Layer 2, not Layer 3.
        
    - trunking can be configured manually on both switches, but there is a protocol called "DTP", which stands for "Dynamic Trunking Protocol", that allows switches to negotiate trunk links dynamically. However, it is not recommended to rely on DTP for security reasons, because it can be exploited in VLAN hopping attacks.
        
    - unlike Packet Tracer, on some real Cisco switches, we may encounter an error when the trunk encapsulation is set to auto and cannot be configured directly to trunk mode. This can be solved by typing the command "switchport trunk encapsulation dot1q", if the switch supports multiple encapsulation types.
        
    - in GNS3, we can inspect network traffic using the built-in Wireshark integration
        
    - the tag is an extra field that includes a VLAN ID, which identifies the VLAN to which the frame belongs
        
    - VLAN 1 is the default VLAN and is also the default native VLAN on many Cisco switches. Using VLAN 1 as the native VLAN is not recommended for security reasons. We should use a dedicated, unused VLAN as the native VLAN instead.
        
    - if we configure different native VLANs on two switches connected through a trunk link, we will get a "native VLAN mismatch" warning
        
    - switches can communicate with each other using protocols like "CDP"
        
    - when a VLAN is configured as the native VLAN, its frames are not tagged when sent over an 802.1Q trunk by default
        
    - misconfiguration of the native VLAN can contribute to VLAN hopping attacks
        
    - the native VLAN is used to handle untagged traffic on an 802.1Q trunk link and can support interoperability with devices that send untagged Ethernet frames
        
    - we can configure VLAN 999 as the native VLAN if we do not need to use VLAN 1 for native VLAN functionality
        
    - "$ show interfaces trunk" command is used to display trunk information
        
    - if we do not need native VLAN functionality for any particular VLAN, it is better to configure an unused VLAN (such as VLAN 999) as the native VLAN on both switches and avoid using it for normal network traffic


pratique :
----------------------

PacketTracer Project :
------------------------------------------------

- objective :
    
    - we want to make pc0 and pc3 in the same vlan on different switches
        
    - we want to make pc1 and pc2 in the same vlan on different switches


        
- configuration :
    
    - creating VLANs :
        
        - switch 1 configuration :
            
            - creating VLAN 10 :
                
                - $ enable
                    
                - $ conf t
                    
                - $ vlan 10
                    
                - $ name VLAN10
                    
                - $ int f0/1
                    
                - $ switchport mode access
                    
                - $ switchport access vlan 10
                    
            - creating VLAN 20 :
                
                - $ vlan 20
                    
                - $ name VLAN20
                    
                - $ int f0/2
                    
                - $ switchport mode access
                    
                - $ switchport access vlan 20
                    
        - switch 2 configuration :
            
            - creating VLAN 10 :
                
                - $ enable
                    
                - $ conf t
                    
                - $ vlan 10
                    
                - $ name VLAN10
                    
                - $ int f0/1
                    
                - $ switchport mode access
                    
                - $ switchport access vlan 10
                    
            - creating VLAN 20 :
                
                - $ vlan 20
                    
                - $ name VLAN20
                    
                - $ int f0/2
                    
                - $ switchport mode access
                    
                - $ switchport access vlan 20
                    
    - creating trunk interface :
        
        - switch 1 configuration :
            
            - $ conf t
                
            - $ int g0/1
                
            - $ switchport mode trunk
                
            - $ switchport trunk encapsulation dot1q
                
        - switch 2 configuration :
            
            - $ conf t
                
            - $ int g0/1
                
            - $ switchport mode trunk
                
            - $ switchport trunk encapsulation dot1q
                
    - allowing specific VLANs on trunks :
        
        - $ switchport trunk allowed vlan 10,20
            
    - configuring native VLAN :
        
        - switch 1 configuration :
            
            - $ switchport trunk native vlan 999
                
        - switch 2 configuration :
            
            - $ switchport trunk native vlan 999



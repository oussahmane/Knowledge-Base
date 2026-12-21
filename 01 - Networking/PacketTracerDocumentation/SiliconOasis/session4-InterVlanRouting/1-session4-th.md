

theorique :
-------------------------

        
- observations :

    - vlans in layer 2 switches cant comminucats with each others without routing 
    - we need router between vlans to communicates with others (or firewall)
    - we have 3 main option to route vlans (inter-vlan routing) :
	    - 1- we asigne every vlan to a specific physical route interface, which will consume router ports and resources (we dont use it generally)
	    - 2- (router hones trick) we assign one port as a trunk between the switch and the router and we exchange data by "the vertual dotq tagging" for every frame, example for interface G0/0/1, we will configure virtual interfaces G0/0/1.10, G0/0/1.20 ... ext
	    - 3- using the switch itself for routing its own between its own vlans
	- the second methode :
		- the "tag" of the frames in intervlans switching is the protocol "802.1Q"
		- in intervlan switching, the frame is tagged with multiple vlan (source and distination), due to using the same cable "trunk" in transporting data between multiple vlans
		- the frames are comming from and going to native vlans dont got "taged" (no dot1Q tag)
	- the third methode :
		- in this methode we use "SVI" which stad for switches virtual interfaces, (the one we used to configure ip address and connect ssh or telnet in CCNA1)
		- the SVI is a virtual interface that became the default getaway to the devices assigned to the the vlans SVI
		- to add a router in this case, we use (static routing), we configure a "route" to transfer traffic from and into the vlans SVIs to the router (which we will see in the end of CCN2 in "static routing")
		- to apply this methode we have to type the command "$ ip routing", to make the switch route between its vlans
		- to make the switch act like a switch we type command "$ no ip routing", and if we want it to act like a router we type command "$ ip routing", and in the last case we have to configure a route to the router if it exist, because the switch now is behaving like he is already a router too
		- 




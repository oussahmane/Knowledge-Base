configuring vlans

requirement :
1 switch
4 pc
2 vlans



show vlan

show vlan brief

// assign an interface to a vlan
enable
conf t
interface f0/2
switchport mode access
switchport access vlan 5

// configuring the vlan interface
interface vlan 5

//configuring the vlan itself
vlan 5
name Student_Vlan



interface

vlans svi


automation :
- we can do automation for configuration using python script
- we can do automation for configuration using llm and generate a rapport  
a lab
creation switch using gns3


medusa

ollama

llm studio

ollma run model name
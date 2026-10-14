# Class Lab 5-1
## Lab Description:
In this lab, we used Packet Tracer to create a small enterprise simulation which has DHCP, DNS, and VLANs.

## Useful Commands:
* `interface range FastEthernet 0/[X-Y]`: Sets a range of ports to configure at the same time
* `switchport access vlan [VLAN NUMBER]`: Sets the vlan for the range of ports above
* `switchport mode truck`: Sets encapsulation for trunk ports on 3650 multilayer switches
* `hostname [HOSTNAME]`: Sets hostname for the system
* `vlan [NUMBER]`: Creates a vlan and allows you to edit it
* `name [NAME]`: Sets a name for the vlan
* `switchport trunk allowed vlan [VLAN#,VLAN#,...]`: Allows a list of vlans in the trunk port
* `ip routing`: Allows routing for multilayer switches
* `interface vlan [VLAN NUMBER]`: Brings you to the vlan interface config
* `ip address [GATEWAY ADDR] [SUBNET MASK IP]`: Sets up the ip address for the vlan
* `no shutdown`: Enables the vlan interface, do this for both making the ethernet interface have the vlan setup and for setting up the vlan ip address for routing!
* `copy run start`: Saves configurations

## Issues Encountered:

1. The first issue I encountered was that the vlans I setup could not ping between other machines in different VLANs. It turns out that the edge switches do not need to have the VLANs attached to IP addresses, and that was preventing them from pinging other machines. Once those were removed, I was able to ping correctly.

1. The second issue I faced was with the DNS. I couldn't connect properly to the DNS server or setup the webpage for both DNS addresses. Even though DNS was correctly assigned by the DHCP server, machines connected to the DNS couldn't ping it or connect to it.

## Lab Questions:
### Things to consider
### Reflection

***
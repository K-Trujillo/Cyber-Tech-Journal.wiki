# Class Lab 4-1
## Lab Description:
In this lab, we created a small enterprise network using multilayer switches to enable routing for different vlans.

## Useful Commands:
- `interface range FastEthernet 0/[X-Y]`: Sets a range of ports to configure at the same time
- `switchport access vlan [VLAN NUMBER]`: Sets the vlan for the range of ports above
- `switchport mode truck`: Sets encapsulation for trunk ports on 3650 multilayer switches
- `hostname [HOSTNAME]`: Sets hostname for the system
- `vlan [NUMBER]`: Creates a vlan and allows you to edit it
- `name [NAME]`: Sets a name for the vlan
- `switchport trunk allowed vlan [VLAN#,VLAN#,...]`: Allows a list of vlans in the trunk port
- `ip routing`: Allows routing for multilayer switches
- `interface vlan [VLAN NUMBER]`: Brings you to the vlan interface config
- `ip address [GATEWAY ADDR] [SUBNET MASK IP]`: Sets up the ip address for the vlan
- `no shutdown`: Enables the vlan interface, do this for both making the ethernet interface have the vlan setup and for setting up the vlan ip address for routing!
- `copy run start`: Saves configurations

## Issues Encountered:

For this lab, towards the end I was not able to ping from outside the vlan. I was able to ping the router for the vlan, however, anything outside of it I could not ping. I've tried troubleshooting the issue, and while I believe it has to do with an issue in the routing somewhere, I am not sure where exactly the issue lies.

***
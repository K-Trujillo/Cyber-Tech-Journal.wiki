# Class Lab 3-3
## Lab Description:
In this lab, we configured DHCP for the network built prior in labs 2-1 and 3-2. In 3-2, we added a simple server and added it directly to East Core Switch 01, setting up the MGMT vlan on vlan 1 and allowing IP routing for it. This lab, we turn the server into the DHCP server, created DHCP server pools, and added ip helpers for every vlan interface.

## Useful Commands:
- `interface range FastEthernet 0/[X-Y]`: Sets a range of ports to configure at the same time
- `switchport access vlan [VLAN NUMBER]`: Sets the vlan for the range of ports above
- `ip routing`: Allows routing for multilayer switches
- `interface vlan [VLAN NUMBER]`: Brings you to the vlan interface config
- `ip address [GATEWAY ADDR] [SUBNET MASK IP]`: Sets up the ip address for the vlan
- `no shutdown`: Enables the vlan interface, do this for both making the ethernet interface have the vlan setup and for setting up the vlan ip address for routing!
- `ip helper-address [IP ADDRESS OF DHCP SERVER]`: Allows for DHCP relay for other vlan interfaces

## Issues Encountered:

For lab 3-2, I encountered an issue where even though I setup the vlan interface ip for the MGMT vlan, I still couldn't ping the router. It turns out that I did not put `no shutdown` to enable the ip for it despite having `no shutdown` for the ethernet interface that the vlan was connected to.

For lab 3-3, I only encountered some hiccups trying to create the server pools in the DHCP server. After I set them up, all of the devices were able to have DHCP proper and were able to ping each other.

***
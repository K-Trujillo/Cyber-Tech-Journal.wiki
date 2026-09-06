# Class Lab 2-1
## Lab Description:
In this lab, designed a subnet and then implemented it in a network using packet tracer.

## Useful Commands:
- `interface range FastEthernet 0/[X-Y]`: Sets a range of ports to configure at the same time
- `switchport access vlan [VLAN NUMBER]`: Sets the vlan for the range of ports above
- `ip routing`: Allows routing for multilayer switches
- `interface vlan [VLAN NUMBER]`: Brings you to the vlan interface config
- `ip address [GATEWAY ADDR] [SUBNET MASK IP]`: Sets up the ip address for the vlan

## Issues Encountered:

I encountered an issue early on in the lab where I couldn't ping between two machines on the same vlan. It turns out that I had connected the two end devices to the wrong FastEthernet port, and once I did that I was able to ping between the two devices as intended.

***
# Class Lab 4-1
## Lab Description:
In this lab, we went through Cisco Packet Tracer once more to trace ARP packets between networks.

## Useful Commands:
* ``arp -a``: Shows the IP and physical addresses of all the networks connected to the switch.
* ``ping``: Allows the user to ping different networks
* ``enable``: In the switch CLI menu, entering ``enable`` allows the user basic admin functions
* ``show mac-address-table``: In the switch CLI menu, entering ``show mac-address-table`` displays the MAC address table of all PC networks attached to the switch

## Issues Encountered:
While trying to ping the other PCs on the network, I kept getting timed out requests from the other computers. By troubleshooting this, I figured out that I had misconfigured the computers and that their IP and Subnet Masks were not properly setup (they were empty). After rectifying this issue and giving them the correct configurations, I was able to properly ping all of the computers in the network.

## Lab Questions
### Things to consider:
N/A - No tech journal questions present in this lab

***
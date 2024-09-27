# Class Lab 5-1
## Lab Description:
In this lab, we used Cisco Packet Tracer to build a network and capture packets using a sniffer.

## Useful Commands:
* ``ping``: Allows the user to ping another network
* ``config``: Clicking on any of the devices brings up a config setting, which allows the user to set up IP, Gateway, and Subnet addresses for the device.
* ``physical``: Clicking on any of the devices brings up a physical setting, which allows the user to turn on and off the device, as well as configure how many ports a device can have.

## Issues Encountered:
During the lab, I encountered issues trying to ping the PING ME PC from the HELLO PC. At first, the ping was unsuccessful and resulted in a request time out. I assumed that maybe the issue was at Layer 1, so I redid the wire connections between the devices and tried pinging again. The ping failed again, so instead I decided to ping the other PCs connected to the same switch to see if there was any issue there. When the ping was successful, I realized that it was either a Layer 2 or 3 issue that was occurring whenever I tried to ping a device that was connected to the router. I double checked and reconfigured the IP, gateway, and Subnet masks and realized that I had misconfigured one of the subnet masks for PC3. After resolving the issue, I was able to ping the PING ME PC with no issue.

## Lab Questions
### Things to consider:
How did you connect to a router?
* To connect to a router using an end device, you need to use a copper cross-over wire. For devices such as switches and sniffers, you connect them to a wire using a copper straight-through wire. As well in the router, you must assign the IPv4 and the subnet masks of each of the Fast Ethernet ports. In the IPv4 address box in the configuration file, you must enter the default gateways of each of the devices that are connected to that port. This allows for other networks connected to the router to ping any devices that are connected to that router.

***
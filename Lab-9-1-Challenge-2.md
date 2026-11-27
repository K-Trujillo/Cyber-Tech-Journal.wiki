# Class Lab 9-1 Challenge 2
## Lab Description:
In this lab, continued from Challenge 1 and implemented the rest of the networks in the file. Then,.

## Useful Commands:
- `interface [INTERFACE NAME] [NUMBER/NUMBER]`
- `ip address [IP ADDRESS] [SUBNET MASK]`
- `router ospf [INSTANCE NUMBER]`: Configures OSPF for a router
- `network [NETWORK ADDR] [WILDCARD MASK] area [AREA NUMBER]`: Sets up advertising for OSPF networks. To calculate wildcard masks, I used this website: https://4calculators.com/calculators/wildcard-mask-calculator/
- `sh ip route`: Shows IP routes for OSPF
- `vlan [NUMBER]`
- `name [STRING-NAME]`
- `ip route 0.0.0.0 0.0.0.0 [IP ADDR]`: Sets the default route instead to a defined IP address
- `default-information originate`: OSPF config to send default route to other routers in the defined area
- `redistribute ospf [OSPF NUM FOR ROUTER]`: Advertises all routes for BGP
- `router bgp [ROUTER ID]`: Sets up BGP for a router
- `neighbor [ADDR OF PEER] remote-as [AS OF PEER]`: Identifies peers for BGP routing
- `network [NET ADDR] mask [SUBNET MASK]`: Advertises networks within the AS

## Procedure
1. Set up networking for the other routers, configure interfaces and VLANs as required
1. Change the IP route for BTV-Router to point to directly connected ISP
1. Configure BTV-Router to send default route to other routers in area
1. Configure BGP for BTV router, configure BGP to advertise OSPF routes
1. Set up BGP routing for connecting routers, add neighbors and advertise networks in AS
1. Ensure that you spelled things proper, be careful with router IDs for BGP
1. Test connectivity with PDU packets quickly to see if the routes are communicating correctly

## Issues Encountered:
I encountered an issue where the peer AS wasn't configured correctly. The networks couldn't broadcast their routes correctly, and I deduced it to being an issue with the Pacific ISP in specifically. It ended up being an issue where I had mistyped an ID or address, and I needed to restart part of the lab since it wouldn't let me fix the mistake in CLI.

## Lab Questions:
### Things to consider
### Reflection

***
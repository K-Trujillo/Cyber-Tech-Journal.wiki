# Class Lab 9-1 Challenge 1
## Lab Description:
In this lab, we used OSPF to setup the connection between the BTV and MTL networks.

## Useful Commands:
- `interface [INTERFACE NAME] [NUMBER/NUMBER]`
- `ip address [IP ADDRESS] [SUBNET MASK]`
- `router ospf [INSTANCE NUMBER]`: Configures OSPF for a router
- `network [NETWORK ADDR] [WILDCARD MASK] area [AREA NUMBER]`: Sets up advertising for OSPF networks. To calculate wildcard masks, I used this website: https://4calculators.com/calculators/wildcard-mask-calculator/
- `sh ip route`: Shows IP routes for OSPF
- `vlan [NUMBER]`
- `name [STRING-NAME]`

## Issues Encountered:
I encountered an issue where I couldn't ping from the devices in the BTV network to the MTL network. The two routers were able to ping each other, and devices from the BTV network could ping the MTL router. However, I could not ping between the end devices on both networks. The 172.16.20.0/24 network was not being added to the OSPF list for the BTV router, and I am unsure why. I did have to add the BTV router networks to the MTL router's table so that I could ping between the routers and the BTV devices to the MTL router.

## Lab Questions:
### Things to consider
### Reflection

***
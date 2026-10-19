# Class Lab 6-2
## Lab Description:
In this lab, we set up PAT IP translations to allow a private addresses in a local network to access a public network.

## Useful Commands:
- `interface [INTERFACE NAME] [NUMBER/NUMBER]`
- `ip address [IP ADDRESS] [SUBNET MASK]`
- `ip route [NETWORK ADDRESS] [SUBNET MASK] [GATEWAY ADDRESS]`: Sets the default route for the router
- `ip nat inside`: Define this for the private network (usually in fast ethernet)
- `ip nat outside`: Define this for the outside network (usually in serial)
- `ip nat pool [NAME] [FIRST IP IN POOL] [LAST IP IN POOL] netmask [NETMASK OF THE OUTSIDE NETWORK]`: Creates an address pool of public IP addresses that internal networks can use
- `access-list [LIST NUMBER] permit [INTERNAL IP NETWORK ADDRESS] [NETMASK OF OUTSIDE NETWORK BUT BACKWARDS]`: Creates an access list for which internal IP addresses can use the public ip pool defined above
- `ip nat inside source list [ACCESS LIST NUM] pool [NAT POOL] overload`: Assigns pool and access rule to interface with NAT statement. The access list can be translated to the PAT IP
- `show ip nat translations`: shows the NAT table

## Screenshots:
### NAT Table
<img width="697" height="683" alt="deliverable1" src="https://github.com/user-attachments/assets/cb120b91-25d7-48a0-a9d9-5bf2aa3ada88" />

### PC Connections
<img width="832" height="679" alt="deliverable2a" src="https://github.com/user-attachments/assets/a8988068-2e83-4a10-aa46-57b60521aaeb" />

<img width="818" height="663" alt="deliverable2b" src="https://github.com/user-attachments/assets/1e05bb05-4ce5-4c42-a4b6-87eb835de084" />

## Issues Encountered:

## Lab Questions:
### Things to consider
### Reflection

***
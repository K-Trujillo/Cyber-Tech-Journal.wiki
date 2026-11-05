# Class Lab 6-3
## Lab Description:
In this lab, we set up PAT IP translations in a simulation for Champlain and CNCS labs.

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
<img width="1405" height="662" alt="image" src="https://github.com/user-attachments/assets/b05ff3cc-3c8c-4f35-b374-dbf490959f2c" />

<img width="696" height="682" alt="image" src="https://github.com/user-attachments/assets/7f2c35a4-d23e-4812-9afa-2f7ca69f9e32" />

### PC Connections:
<img width="1611" height="790" alt="image" src="https://github.com/user-attachments/assets/bc27b971-048e-4715-885f-8d397702085d" />

<img width="927" height="682" alt="image" src="https://github.com/user-attachments/assets/e3efb9eb-276f-4a2a-8923-2f4f460a0ab3" />

## Issues Encountered:
I noticed that after setting up my NAT translations, the NAT table would not show up right away after I had set it up. I had to check the connectivity between the IP addresses, in which after I did that, the NAT table showed.

## Lab Questions:
### Things to consider
### Reflection

***
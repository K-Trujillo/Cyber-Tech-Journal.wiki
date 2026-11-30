# Class Lab 11-1
## Lab Description:
In this lab, continued from Challenge 1 and implemented the rest of the networks in the file. Then,.

## Useful Commands:
- `interface [INTERFACE NAME] [NUMBER/NUMBER]`
- `ip address [IP ADDRESS] [SUBNET MASK]`
- `ip access-list [STANDARD/EXTENDED] [ACL NAME]`: Creates an ACL list, either as standard or extended
- `deny [IP ADDRESS] [SUBNETMASK] | deny [IP/TCP] [IP ADDRESS/NETWORK ADDR] [SUBNETMASK] host [HOST IP ADDR] eq [PORT NUM]`: Denies access from an IP address or network
- `permit [IP ADDRESS] [SUBNETMASK] | permit [IP/TCP] [IP ADDRESS/NETWORK ADDR] [SUBNETMASK] host [HOST IP ADDR] eq [PORT NUM]`: Permits access from an IP address or network
- `ip access-group [ACL NAME] [IN/OUT]`: Assigns an ACL to an interface to filter traffic either going in or out

*Best practice is to set up ACLs to the closest router connection to the network it is affecting.

## Issues Encountered:
No issues were encountered during this lab.

## Lab Questions:
### Things to consider
### Reflection

***
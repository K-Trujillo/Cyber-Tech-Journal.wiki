# Class Lab 4-1
## Lab Description:
In this lab, we'll create a small enterprise simulation from scratch.

## Network:
| Name | Vlan | IP Network | Netmask | Gateway |
| ---- | ---- | ---------- | ------- | ------- |
| West Clinic | 100 | 192.168.10.0 | /24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0 | /24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0 | /24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0 | /24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0 | /24 | 192.168.30.1 |
| West Clinic | 310 | 192.168.31.0 | /24 | 192.168.31.1 |

## Useful Commands:
- `enable`: Let's you edit things in the router
- `config t`: Brings you to edit the configs in the terminal
- `hostname [HOSTNAME]`: Changes hostname of the router

- `interface range FastEthernet 0/[X-Y]`: Sets a range of ports to configure at the same time
- `switchport access vlan [VLAN NUMBER]`: Sets the vlan for the range of ports above
- `ip routing`: Allows routing for multilayer switches
- `interface vlan [VLAN NUMBER]`: Brings you to the vlan interface config
- `ip address [GATEWAY ADDR] [SUBNET MASK IP]`: Sets up the ip address for the vlan
- `no shutdown`: Enables the vlan interface, do this for both making the ethernet interface have the vlan setup and for setting up the vlan ip address for routing!
- `ip helper-address [IP ADDRESS OF DHCP SERVER]`: Allows for DHCP relay for other vlan interfaces

## Process

- I first created the barebones of the network by adding the multilayer switches, the dumb switches, and the endpoint devices. As well, I added a small note towards the bottom with the vlan and IP information that I could easily copy-paste in Packet Tracer.
<img width="1164" height="904" alt="image" src="https://github.com/user-attachments/assets/a8832c65-b596-4978-9a73-03db8eb59819" />

- After that, I looked into how to use the CLI to change the name of the switch.
<img width="428" height="86" alt="image" src="https://github.com/user-attachments/assets/43fc68fa-2abb-4774-a040-99cff6a1157c" />

- I proceeded to do this with all of the other multilayer switches.


## Issues Encountered:

## Resources:

- https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/software/release/3e/vlan/configuration_guide/b_vlan_3e_3650_cg/b_vlan_3se_3650_cg_chapter_011.html#task_1197558

***
# Lab 02
## Lab Description:
Port Forwarding

## Useful Commands:

**Ubuntu:**

**Rocky:**

**VyOS:**
* `set nat destination rule [RULE #] description "[DESCRIPTION]"`: Description for the new rule
* `set nat destination rule [RULE #] outbound-interface name [INTERFACE]`: Sets the outbound interface for connecting a network for NAT
* `set nat destination rule [RULE #] source address [IP ADDRESS]/[SUBNET MASK]`: Sets the network IP and subnet to be connected to the outbound for NAT
* `set nat destination rule [RULE #] translation address masquerade`: Sets the new rule for IP masquerading

## Issues Encountered:
Despite setting up Google Remote Desktop, I remain unable to connect to the Ubuntu system through it. When setting up NAT for LAN, I accidentally put it in rule 10 as well, before finding out it needs to be in a separate rule.
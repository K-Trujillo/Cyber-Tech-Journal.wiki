# Lab 6.1
## Lab Description:
Port Forwarding

## Useful Commands:

**Ubuntu:**

**Rocky:**

**VyOS:**
* `set nat destination rule [RULE #] description "[DESCRIPTION]"`: Description for the new rule
* `set nat destination rule [RULE #] inbound-interface name [INTERFACE]`: Sets the inbound interface for connecting a network for NAT
* `set nat destination rule [RULE #] destination port [PORT NUMBER]`: Sets the destination port
* `set nat destination rule [RULE #] destination protocol [PROTOCOL]`: Sets the protocol for NAT forwarding
* `set nat destination rule [RULE #] translation address [IP ADDRESS]`: Sets the address to be translated
* `set nat destination rule [RULE #] translation port [PORT NUMBER]`: Sets the port number to be translated

## Issues Encountered:
Despite setting up Google Remote Desktop, I remain unable to connect to the Ubuntu system through it. When setting up NAT for LAN, I accidentally put it in rule 10 as well, before finding out it needs to be in a separate rule.
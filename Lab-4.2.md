# Lab 4.2
## Lab Description:
Network Firewalls

## Useful Commands:

**Ubuntu:**

**Rocky:**

**Vyos:**
* `set firewall zone [ZONE NAME]`: Creates a named firewall zone
* `set firewall zone [ZONE NAME] member interface [ETHERNET INTERFACE]`: Links the zone to an ethernet interface
* `set firewall ipv4 name [RULE NAME] default-action drop`: Creates a default drop rule for the firewall rule
* `set firewall ipv4 name [RULE NAME] default-log`: Creates a default log for the firewall rule
* `set firewall zone [ZONE NAME] firewall name [RULE NAME]`: Assigns a firewall to a zone
* `set firewall ipv4 name [RULE NAME] rule [#] action "[ACTION TYPE]"`:
* `set firewall ipv4 name [RULE NAME] rule [#] protocol "[PROTOCOL]"`:
* `set firewall ipv4 name [RULE NAME] rule [#] destination port [PORT NUMBER]`:
* `set firewall ipv4 name [RULE NAME] rule [#] destination address [IP ADDRESS]`:
* `set firewall ipv4 name [RULE NAME] rule [#] source address [IP ADDRESS]`:
* `set firewall ipv4 name [RULE NAME] rule [#] outbound-interface name [INTERFACE]`:
* `set firewall ipv4 name [RULE NAME] rule 1 state established`:

**Tips:**

## Issues Encountered:
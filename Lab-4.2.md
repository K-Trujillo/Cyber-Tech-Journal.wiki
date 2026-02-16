# Lab 4.2
## Lab Description:
Network Firewalls

## Useful Commands:

**Ubuntu:**

**Rocky:**

**Vyos:**
* `set firewall ipv4 name WAN-to-DMZ rule 10 action "[ACTION TYPE]"`:
* `set firewall ipv4 name WAN-to-DMZ rule 10 protocol "[PROTOCOL]"`:
* `set firewall ipv4 name WAN-to-DMZ rule 10 destination port [PORT NUMBER]`:
* `set firewall ipv4 name WAN-to-DMZ rule 10 destination address [IP ADDRESS]`:
* `set firewall ipv4 name WAN-to-DMZ rule 10 outbound-interface name [INTERFACE]`:
* `set firewall ipv4 name DMZ-to-WAN rule 1 state established`:

**Tips:**
* Make sure to remember the password generated! Like she said, it's very long and you need to type it in correctly
* To access the interface, type in `https://<wazuh-dashboard-ip>` (It HAS to be https!)
* Make sure to reload the interface after setting up the new agent!

## Issues Encountered:
Encountered an issue installing Wazuh through an SSH session from MGMT01. I had to go to the Wazuh machine itself to install Wazuh properly.
# Lab 4.2
## Lab Description:
Network Firewalls

## Useful Commands:

**Vyos:**
* `set firewall zone [ZONE NAME]`: Creates a named firewall zone
* `set firewall zone [ZONE NAME] member interface [ETHERNET INTERFACE]`: Links the zone to an ethernet interface
* `set firewall ipv4 name [RULE NAME] default-action drop`: Creates a default drop rule for the firewall rule
* `set firewall ipv4 name [RULE NAME] default-log`: Creates a default log for the firewall rule
* `set firewall zone [ZONE NAME] firewall name [RULE NAME]`: Assigns a firewall to a zone
* `set firewall ipv4 name [RULE NAME] rule [#] action "[ACTION TYPE]"`: Sets the action type for the firewall rule - REQUIRED
* `set firewall ipv4 name [RULE NAME] rule [#] protocol "[PROTOCOL]"`: Sets the protocol for the firewall rule - REQUIRED
* `set firewall ipv4 name [RULE NAME] rule [#] destination port [PORT NUMBER]`: Sets the destination port for a firewall rule
* `set firewall ipv4 name [RULE NAME] rule [#] destination address [IP ADDRESS]`: Sets the destination address for a firewall rule
* `set firewall ipv4 name [RULE NAME] rule [#] source address [IP ADDRESS]`: Sets the source address for a firewall rule
* `set firewall ipv4 name [RULE NAME] rule [#] outbound-interface name [INTERFACE]`: Sets the outbound interface for a firewall rule
* `set firewall ipv4 name [RULE NAME] rule 1 state established`: Sets the firewall rule to have established connections
* `show configuration commands > /config/[FILE NAME].txt`: Exports all configurations as a text file
* `scp [DIRECTORY/FILE NAME] [USERNAME]@[IP ADDRESS]:[PATH/TO/DESTINATION/FILE NAME]`: Exports a file to another VM to the desired location
* `show firewall zone-policy`: Shows all the zone policies for the firewall

**Tips:**
- Always make sure that you add in action [ACTION TYPE] and set the protocol type when adding in a new firewall rule!
- Always double check your configurations when setting up the firewall!
- Use SCP to transfer your configuration files over to another machine!
- Always make sure to double check the instructions for the lab!
- Always remember or write down your passwords!
- You can use tab in Vyos to show the available options for a specific command

## Issues Encountered:

Many.

I encountered many issues regarding the firewall setup for both the fw01 and fw-mgmt VMs. These mainly included connectivity problems between the different networks not being able to communicate with each other. These were resolved by adjusting the rules either to accept connections from certain outside machines or adjusting the range of IP addresses needed. Troublshooting and determining where the problem in was vital as well, isolating where a problem is using connectivity checks and looking through logs to see where the firewall is dropping the connection packets.

## Vyos Firewall Configurations:

**FW01**: [Configs](https://github.com/K-Trujillo/Cyber-Tech-Journal/blob/main/fw_configs/fw01-config.txt)

**FW-MGMT**: [Configs](https://github.com/K-Trujillo/Cyber-Tech-Journal/blob/main/fw_configs/fw-mgmt-config.txt)
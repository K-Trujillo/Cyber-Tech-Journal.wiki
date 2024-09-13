# Class Lab 3-2
## Lab Description:
In this lab, we used Wireshark to capture ping requests between two VMs and record their source and destination addresses.

## Useful Commands:
* ``ctrl + c``: Using this in Linux terminal stops processes like ``ping`` and exits out of processes like ``nslookup``
* ``ping``: Allows the user to ping addresses
* ``filter: icmp``: Using ``icmp`` in the filter section of Wireshark allows you to filter packets by their protocol.

## Issues Encountered:
No technical issues encountered during the lab. No issues in Wireshark or faulty ping requests encountered either.

## Lab Questions
### Things to Consider
Make sure you understand ARP
* Address Resolution Protocol broadcasts to all F's in a MAC address. However, repeatedly broadcasting the IP is inefficient, so instead the recently resolved MAC addresses from the IP are stored in a cache by the OS. You can also view the broadcast with the ARP packets in transit using tools such as Wireshark to see before it is cached.

***

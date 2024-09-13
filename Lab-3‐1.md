# Class Lab 2-1
## Lab Description:
In this lab, we began using Wireshark to track and capture ARP packets in transit

## Useful Commands:
* ``ifconfig``
* more here

## Issues Encountered:
I encountered an issue trying to ping Google in this lab. Rather than pinging Google and receiving it's ARP packet, I only received the default gateway of my own machine instead. I tried multiple times, but I continued to encounter the same issue of not reaching Google's MAC address.

## Lab Questions
### Things to consider:
Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.
* To dump your ARP cache in Linux, you can use the ``arp -d`` command. However, if there are issues in using that command, you can run ``sudo ip -s -s neigh flush all``

***

# Class Lab 3-1
## Lab Description:
In this lab, we began using Wireshark to track and capture ARP packets in transit

## Useful Commands:
* ``ifconfig``: In the Linux terminal, this displays the IP addresses and other information relating to the system.
* ``arp -d``: This clears the ARP cache data on the OS.
* ``sudo``: Allows the user to perform tasks as an administrator.
* ``ip route``: Another command to display the IP of the OS.
* ``ip -s -s neigh flush all``: Another command that allows the user to clear their ARP cache.
* ``arp.dst.hw_mac``: A filter for Wireshark to show the target's MAC address

## Issues Encountered:
I encountered an issue trying to ping Google in this lab. Rather than pinging Google and receiving it's ARP packet, I only received the default gateway of my own machine instead. I tried multiple times, but I continued to encounter the same issue of not reaching Google's MAC address.

## Lab Questions
### Things to consider:
Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.
* To dump your ARP cache in Linux, you can use the ``arp -d`` command. However, if there are issues in using that command, you can run ``sudo ip -s -s neigh flush all``. In this lab, I found that ``arp -d`` didn't work for me and it would give an error whenever I tried to run that command. However, I found that using ``sudo ip -s -s neigh flush all`` worked in clearing my ARP cache. Originally, I had difficulty doing the lab as I was confused on the steps and how to proceed. But after working on it more in class I felt more comfortable performing the tasks and troubleshooting from there.

***

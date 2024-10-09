# Class Lab 7-1
## Lab Description:
In this lab, we created VSLM tables to build subnetting for a network.

## Useful Commands:
* ``Add Simple PDU``: Allows the user to quickly test the connection between two devices or networks. Works similarly to using ``ping`` from previous labs.
* ``Ip configuration``: Allows the user to configure the IPv4, Gateway, and Subnet masks through the desktop interface rather than through the configuration module.
* ``Google Sheets``: I found that using Google Sheets helped a lot in organizing the subnets for each network in a manner that was easy to view and efficient to use. In prior labs, I used Google Sheets' functions to convert decimal to binary (=DEC2BIN), although I didn't use those functions very much during this lab.
* ``Router(config-router)#version 2``: This command sets the RIP protocol to RIP Version 2 for networking.

## Issues Encountered:
I encounter a couple issues during the first and second part of the lab. The first part of the lab I was confused on how to give each network a network address, and I had to get help from my professor to better understand how to get the addresses as well as the broadcast, first usable and last usable hosts. Eventually, I fully understood how to increment each network top-down after seeing the completed subnet table. For Part 2, I encountered issues in trying to add the network addresses to the devices. It was mostly due to the fact that parts of my VLSM table were incorrect, and in order to resolve the issues in the networks in Packet Tracer, I had to fix my tables. Second, I was making very simple mistakes by confusing different subnets and IPs, putting them on the wrong devices. This caused the devices being unable to send PDU packets, and once the correct subnets and IPs were applied, the PDU packets were able to be successfully sent and received by each device in both networks.

## Lab Questions
### Things to consider:
Reflecting on this lab, the areas I had the most difficulty was being able to increment the network addresses top-down and locating the broadcast addresses for those networks. I didn't understand the math regarding the increments, as it was confusing on how exactly each network address was made. As I did the practical part of the lab building the network, the increments began to make more sense. Eventually at the end I had a better understanding of how increments work with network addresses. Adding the increment to the network address and continuing to do so until the last network is made (ex, /21 to /22, 172.16.8.0/21. 172.16.8+8(increment).0 = 172.16.16.0/22). I also found out that doing networking directly with devices made understanding subnets and tables a lot easier as you can properly see whether a network is working correctly or not and troubleshoot from there. The lab required a lot of troubleshooting from me due to confusing some of the subnet and IP addresses and switching them around by accident. This taught me to be more conscious of where I am inputting the addresses, and that I have difficulties with seeing numbers themselves.

***
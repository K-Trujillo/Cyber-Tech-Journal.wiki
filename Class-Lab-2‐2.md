# Class Lab 2-2
## Lab Description:
In this class, we began to use Wireshark observe and capture requests to view MAC addresses.

## Useful Commands:
* ``ping``: Allows the user to ping an address or gateway to determine how many packets were sent/lost.
* ``ipconfig/all``: Allows the user to view the machine description, MAC addresses, IPv4 and IPv6 addresses, and many other specifications on the machine.
* ``icmp``: When typed into Wireshark's filtering system, it allows the user every request and reply packet from both the machine and to the desired gateway.

## Issues Encountered:
During the lab, the main issue I encountered was being able to read Wireshark properly and how to see the information from packets. I wasn't sure where the MAC addresses were in the Ethernet II drop-down. With the help of my professor, it was clarified where the source and destination for MAC addresses are and I was able to complete the lab from there. No other technical issues where experienced.

## Lab Part 1 & 2
### Things to consider:
What is a MAC address and what are its components?
* A MAC address is 6 byte (48 bits) long address displayed in 12 hexadecimal digits. The MAC address provides information to allow data to reach its destination, and is used by NICs to send data between devices. The first 6 hex codes are used to indicate the vendor, and the last 6 values are unique numbers assigned by the vender. MAC addresses provide the physical address and are Layer 2 in the OSI model.

How to get a MAC address.
* You acquire a MAC address by either running ``ipconfig/all`` to view you system's MAC address, or using a program such as Wireshark to view the MAC address of a different machine that you have pinged. When using Wireshark to view a MAC address, the information of the for both the sender and receiver is in the Ethernet II protocol section. This contains the source and destination MAC addresses.

What is Wireshark and how to use it. 
* Wireshark is a program that allows the user to view packets being sent in transit. The user can create a capture or snapshot to record incoming traffic from packets which can be analyzed from there. Wireshark allows the user to view various layers of the OSI Model using its system, and in the case of the lab, Layer 2 of the OSI Model.

How to find a protocol in Wireshark.
* After securing a snapshot of the traffic intercepted, the user can search for both the ICMP Ping Request and Reply responses. These two will allow the user to view the protocols and attached information about those packets in the drop-down menu provided by Wireshark. The menu is at the bottom of the screen, and it contains the Ethernet II, Internet Protocol and Internet Control Message protocols. Clicking on any of these options can give users more detailed information (such as the MAC address in this case) that the protocols contain.

***

## Screenshots

Part 1:

* Record of the IP address of the default gateway
![lab_part_1](https://github.com/user-attachments/assets/e4bc6c58-b927-426f-b2be-77010f2746a5)

* ICMP Ping Request Packet
![lab_part_2](https://github.com/user-attachments/assets/80a388c8-86dd-4dc0-838f-5aa88013baa7)

* ICMP Ping Reply Packet
![lab_part_3](https://github.com/user-attachments/assets/68ad6d07-e4a8-4536-ad06-bc7cfefb32b6)

Part 2:
* IPv4 of Website to ping

![lab_part_4](https://github.com/user-attachments/assets/207a7a92-31f7-4b6a-b465-dad285e4bfa7)

* ICMP Request Packet
![lab_part_5](https://github.com/user-attachments/assets/52f079fc-922a-43c2-8b78-e021558c176d)

* ICMP Reply Packet
![lab_part_6](https://github.com/user-attachments/assets/0233a96f-8470-45a9-9a21-e4226346b8ce)

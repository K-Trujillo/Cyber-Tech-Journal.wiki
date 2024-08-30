# Class Lab 1-1
## Lab Description:
In this lab, we tested the `ipconfig`, `ipconfig/all`, `ping`, `tracert`, and `nslookup` command line commands in the Windows VM.

## Useful Commands:
* `ipconfig`: Returns the IP configuration of a network, includes IPv4 addresses, Subnet Masks, and Default Gateways.
* `ipconfig/all`: Returns the machine description, Physical Address (MAC) and DNS Servers (most importantly). Provides a wealth of information on the machine.
* `ping`: Allows the user to ping an address or gateway to determine how many packets were sent/lost.
* `tracert`: Goes over the amount of steps routers traveled between the users' computer and the address entered.
* `nslookup`: Allows the user to view the domain name of an address, as well as its IPv4 and IPv6 addresses.

## Issues Encountered:
I encountered an issue when trying to ping my own gateway. At first, I entered in the Default Gateway address, which resulted in a failure. I then went to disable the fire wall and attempt to ping the gateway again, but was met with the same result. Then I realized that I was pinging the Default Gateway, not the actual IPv4 address. When I pinged the IPv4 address, I received a successful ping.

***

## Lab Part 1
IP Config & Ethernet Adapter
* IPv4 Address: 184.171.149.232
* Subnet Mask: 255.255.255.0
* Default Gateway: 184.171.149.250

IP Config/All
* Physical Address: 00-0C-29-E0-26-E5
* DNS Server: 216.93.145.253 216.93.145.247

Connectivity Test
* Successful Ping of Default Gateway: Yes
* Successful Ping of Google: Yes

***

## Lab Part 2
Tracert of Google
* Number of Hops: 12

DNS/Nslookup (Domain Name Service)
* Bing: 1 IPv6, 2 IPv4
* Champlain: 2 IPv6, 1 IPv4

***
## Screenshots
Ipconfig:
![ipconfig](https://github.com/user-attachments/assets/8e22bca5-f6c0-4e35-9cc5-4eabaa443436)

Ipconfig/all:
![ipconfig_all](https://github.com/user-attachments/assets/4d672795-2552-41c8-9aec-5194a5ec4350)

Ping Gateway:
![ping_gateway](https://github.com/user-attachments/assets/bb7841f2-ac27-4351-acf3-ecc0c10ea0be)

Ping Google:
![ping_google](https://github.com/user-attachments/assets/80908be9-67d7-4457-87fd-d8f71212f7ff)

Tracert Google:
![tracert_google](https://github.com/user-attachments/assets/4467ff67-5b1d-4a3a-8b0d-ac809f295ad0)

DNS Lookup/nslookup:
![nslookup](https://github.com/user-attachments/assets/dc3860c1-5ab9-4301-875e-1b1e40dffabf)

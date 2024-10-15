# Midterm Review
Review notes for the midterm on 10-15-24

## Need To Know
* 4 common LAN Topologies
   * Star
   * Mesh
   * Tree
   * Buss
* Physical Address (aka MAC Address)
   * 48 bits in length
* Command to view IP configuration in Windows
   * ``ipconfig`` & ``ipconfig/all``
* OSI Model layers
   * PDNTSPA (**P**eople **D**on't **N**eed **T**hose **S**tupid **P**ackets **A**nyways)
   * Physical (Hubs)
   * Datalink (Switches)
   * Networking (Routers)
   * Transport
   * Session
   * Presentation
   * Application
* Role of a "router"
   * Transfer packets between different networks
   * Table of Network IDs and IP addresses
* Network Hub
   * Layer 1 devices
   * Floods out ports to find the MAC address
* Network Switch
   * Layer 2 devices
   * Works like a hub when first turned on; floods ports to find MACs
   * Creates MAC address tables
* Broadcast Domain
   * Logical layer; network that receives broadcasts from each other. In the domain of the network address before the next network (ex, 172.16.8.0-172.16.15.255, with the next network being 172.16.16.0)
* Default Gateway
   * Gateway of last resort
   * Used as the default route in case of the destination network not being in the table
   * Used to send all internet traffic to ISP
* Purpose and function of ARP
   * Address Resolution Protocol
   * Sends a broadcast to all F's in the MAC address
   * Analogy: asks all homes in a zip which one is the street. ARP searches for the owner of the MAC address
   * OS uses ARP to store MAC addresses of recently resolved IPs
   * When you know the IP but you need the MAC address
   * ARP will broadcast to every connection it has
* IPv4 Addresses
   * 32 bits
   * MAC is 48
   * IPv6 is 128
   * Contains network and host ID. Network ID is first part, Host ID is second part. Bits are borrowed from the Host ID.
   * Logical layer, layer 3
* Role of subnet mask
   * The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address is either the: Network (1) or The host (0) position 
   * Both values have to equal 1 (0 + 1 = 0, 1 + 1 = 0, 1 + 0 = 0)
   * Basically, a subnet mask indicates how many bits are used for the Network and how many for the host - subnet Mask chart
   * Used to differentiate between host and network ID
   * Also identify what subnet you belong in
* Simple subnetting
   * Selecting the correct subnet mask
   * Identifying the Network Address (all 0's in Host ID)
   * Identifying the Broadcast Address (all 1's in the Host ID)
   * Identifying useable host ranges in a subnet
* Reserved "private" IP addresses
   * 10.0.0.0/8
   * 172.16.0.0/12
   * 192.168.0.0/24
   * 127.0.0.0/8 Loopback
   * 169.254.0.0/16 Link-Local Host Only
* Using ping to test connectivity
   * ``ping`` command
* Parsing a Wireshark Capture to find the MAC Addresses and IP Addresses in a Packet
* Building a simple LAN in Packet Tracer
   * Must have a router to have multiple LANs
   * Routers allow for multiple LANs

## Subnets
* KNOW INCMREMENTS AND BINARY
* 128-64-32-16-8-4-2-1 (Binary bits)
   * ``AND`` must applied to where the subnet bits are (ex; 11100000, start at 111 and do ``AND`` to find the next increment for the network)
   * 192.168.[HERE].x
   * Increase by increment, ex: x.x.x64, 204.237.242.187/26
   * Next subnet would be 204.237.242.192/26
   * 187+64 = 192

## Commands
* ipconfig - Windows
* Ping - Ping
* Tracert - Hops you make when you make a connection
* ifconfig - Linux
* ip addr - Linux

## Wireshark captures
* Source & Destination IP address
* Source & Destination MAC addresses
* Identify types of packets

/21 is 255.255.248.0 w/ increment of x.x.8.x

153.104.21.10/23
/23 - 255.255.254.0 x.x.4.x
254 = 1111111|0
21 =  0001010|1
20 =  00010100
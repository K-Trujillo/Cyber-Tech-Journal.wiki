# Week Six
## 10-1-24
Notes:

Quiz Review
* Going through quiz 1 questions
* Must have a router to have multiple LANs
   * Putting a switch is just one LAN
   * Routers allow for multiple LANs

Subnetting
* Do reading for IPv4 & Subnetting
* 4 octets make up an IPv4
   * Decimal notations
* Check VLSM Chart

Network Addressing
* MAC address
   * Layer 2
* IP Address
   * Layer 3

IP Address
* 32-bit number - just a string of 1’s and 0’s
* Typically displayed as four 8-bit numbers w/ dots in between

IP Place Values
* Learning the first 8 places in Binary can help
* The highest value in an octet is 255
* Looking at the place values all 1's in the 8 bits is: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255

Network Addressing: IP
* IP Addresses includes both the Network ID and Host ID
* Net ID is always at the beginning of the address
* Tricky Bit:
* IP addresses is always 32 bits but...
   * Net ID can be different lengths - between 8-30 bits
   * Host ID is whatever is left over
   * Subnet Mask - Defines how many bits are in the Net ID

Subnet Mask
* The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address is either the:
  * Network (1) or
  * The host (0) position
  * Both values have to equal 1 (0 + 1 = 0, 1 + 1 = 0, 1 + 0 = 0)
* Basically, a subnet mask indicates how many bits are used for the Network and how many for the host
* Subnet Mask chart

Network Prefixes
* Prefix Mask (aka CIDR Notation)
  * The address is followed by a number that represented the number of bits (prefix length), beginning from the left, that apply to the network
  * A slash (/) is used to separate the address and the prefix length

Subnet Mask
* IP Address: 10.24.36.2 255.255.224.0, Prefix Mask: /19
* Organizations are assigned a network address to use on the internet
  * Aka the zip code
  * However, most organizations need more than one network
* As we have learnt, there are limits to how may hosts can be on a network because too many will cause broadcast issues
* Therefore, organizations can use some of their host bits to create new networks

Rules about IP addresses
* All 0’s in the Host ID refers to the Network itself - cannot
* All 1’s in the Host

Private and Reserved IP range
* Private Ranges not routable on Internet
  * 10.0.0.0/8
  * 172.16.0.0/12
* Reserved Ranges
  * 127.0.0.0/8 Loopback
  * 169.254.0.0/16 Link-Local Host Only
* Subnetting example in slides

### Labs:
- Class Activity 6-1
- Lab 6-1 Subnetting Charts

## 10-4-24
Notes:

(Was not in class that day)

### Labs:
- [Lab 6-2](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-6%E2%80%902)
- Final Project Milestone 1 - Initial Research
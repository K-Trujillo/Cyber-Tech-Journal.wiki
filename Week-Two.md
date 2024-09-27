# Week Two
## 9-6-24
Network Addressing
* MAC Address
* Network devices, have an electronic hardware interface to the LAN called a SEE SLIDES
* The MAC address is 6 bytes (48 bits) in length
* The address is displayed in 12 hexadecimal digits

Hexadecimal

* Base 16
   * Using 16 digits but we only have 10 (0-9) so we use A-F for the others
   * Commonly used in networking because:
      * A Byte (8 bits in binary) can be written as [slides]
      * 2 digits in hex
* Used in HTML for colors

MAC

* A string of 48 strings of 1s and 0s
* The first 6 hex codes are used to indicate the vendor
* The last 6 hexadecimal values are unique numbers assigned by the vendor.
   * 00-AA-00: Intel
   * 00-00-86: Megahertz
* It provides the information that allows data to reach its destination in the LAN

Ipconfig Demo

* Command prompt - ipconfig

MAC

* Layer 2 addressing
* Used by NICS to send data from one device to the next
* As users, we want to use addresses that are assigned logically (not automatically)

IP Addresses

* MAC provides physical address, but not its network address

Network Addressing

* 3 components to a computer's network address
   * Network ID: First part of the IP
   * Host ID: Second part of IP
   * MAC Address: Unique to every adapter
* IP Address
   * 32-bit number
   * Typically displayed as a four 8-bit numbers with dots in between
      * Called dotted decimal notation
      * Each 8-bit number is called an octet
* Contains both a Network ID and the Host ID
* [Examples in slides]
   * 1000 0001 = 128 64 32 16 8 4 2 1 = 128 + 1 = 129
      * 1 is on, 0 is off, numbers are exponential. All in an octet (8 digits of 1s and 0s)
   * Ip is 129.170.18.220
   * Subnet mask is /24
      * Means first 24 bits are Network ID
      * All 1s, no 0s at the end (11111111 111111111 11111111 00000000)
   * Network ID is 129.170.18
   * Host ID is 220
* An organization “owns” 129.170.0.0/16
* This means they can assign any IP address from 129.170.0.1 to 129.170.225.254
* Subnet masks also written in dotted decimal notation

Anatomy of an IPv4 Address

* Devices use binary logic and work with strings of binary numbers. For use the decimal equivalent is much easier to use and remember

OSI and Addressing

* Layer 3 would have the IP addresses of sender and receiver
* Layer 2 would have the MAC addresses of the current (source) and next hop (destination)
* We can see this “decoded” in Wireshark

Wireshark

* Popular tool for capturing network traffic
   * Also called “sniffing”
* Captures all traffic to and from host

Running Wireshark

* View interfaces under “capture”
   * Will show you which NIC is processing traffic

## Labs
* [Class Lab 2-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Class-Lab-2%E2%80%901)
* [Class Lab 2-2](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Class-Lab-2%E2%80%902)
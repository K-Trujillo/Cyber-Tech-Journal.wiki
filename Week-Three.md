# Week Three
## 9/10/24
Notes:

* No lab in tech journals (questions, images, etc.)
* Check sample lab document in Canvas
* Link to tech journal in document (not in comments)
* Do tech journal correctly according to the lab
   * Tech journal closely examined!!
* Resubmits will have late penalty - you have to chose wisely
   * 50% on time
   * 95% 2 days late
      * 75% - That is worth it
      * 45% five days late - Not worth it

LANs and ARP

* A LAN allows connections of devices on the same local network
   * LANs can only communicate “NIC-to-NIC”
   * NICs will only pay attention to packets with it’s own MAC addresses as the Destination MAC
   * OR - Layer 2 Broadcasts with all FF’s in the Destination MAC
   * NIC - Network Interface Card

LAN-HUBs

* LANs have evolved from using a linear bus and then to a Star bus
* Hubs are “dumb” Layer 1 devices
   * They do not inspect any packet addresses -  just send all packets out all ports
   * NICs will accept or Discard based on the MAC address
   * Very rarely used in modern networking - Hubs are "dumb"

LAN Devices-Switches

* Most modern LANs use a switched star topology
* In these networks switches connect devices
* Switched are Layer 2 devices and inspect packets for MAC addresses
* Keep track track of which MAC addresses are are connected to which physical ports

Switch Lookup Tables

* Switches store MAC addresses and Port information in a table
* Different names for table
   * CAM Table
   * MAC Table
   * Lookup Table
* In diagram
   * C sending to A
   * Switch knows to just send to Port 2

How Do switches build tables

* Learn addresses by watching packets
* When switch is first turned on, it acts like a hub until the table is built
* When a switch doesn’t know a MAC address, it will “flood” out all ports similar to a hub

Hubs v. Switches

* Ethernet Hubs
   * Almost obsolete
   * Layer 1 device - examine only the bits
   * Whatever comes in one interface is forwarded out all other interfaces
   * Half-duplex interfaces - Only one device can send or we have a collision
* Ethernet Switches
   * Layer 2 device - examine ethernet frames
   * MAC Address Tables - Filter or flood Ethernet frames
   * Flood - Ethernet broadcasts and unknown unicasts
   * Unknown unicast is when the Destination MAC address is not the switches MAC address table
   * Full-Duplex interfaces - can both send and receive at the same time

ARP

* Address Resolution Protocol
* ARP sends a broadcast to all F’s in the MAC address
* ARP and IP analogy
   * Asks all homes in the zip which one is the street

ARP Cache

* It would be inefficient to ARP broadcast for the same IP over and over
* OS use ARP cache to store the MAC address of recently resolved IP addresses
* Arp command will show info on the cache
* MAC Addresses and Default Gateway
* Based on our lab observations, what happens when a system tries to connect to a system on a different network?
* The system sends an ARP request to the Default Gateway
   * The Layer 2 Header are always addressed for direct NIC-to-NIC communication
   * SO even if the packet is intended for Google the destination for MAC will always be the next NIC
   * As a packet crosses networks, the Later 3 Header (IP) stays the same BUT
   * The Layer 2 Header MAC is re-written as the crosses each router

ARP and Broadcast Domains

* On a modern network, ARP and other broadcasts will cause problems with more than a few thousand hosts
* One of the reasons we create different networks

### Labs
* [Lab 3-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-3%E2%80%901)

## 9/13/24

* No notes, only Lab 3-2

### Labs
* [Lab 3-2](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-3%E2%80%902)
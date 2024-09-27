# Week Four
## 9/17/24
**Notes:**

Routing and Routing Protocols

* Routers are devices that transfer packets between different networks
  * IP network uses the NET ID portion of the IP address to identify the specific network
* Having no routers would be like having no Post Offices
  * There would only be 1 zip code for the entire network
  * All systems would be in the same broadcast domain
  * So, broadcast protocols like ARP would go to all systems

Why?

* Routers inspect the Layer 3 header of packets
* Makes decisions based on the IP network address information in the packet

Switching & Routing Tables

* Switching is Layer 2
  * Look at Layer 2 headers and monitor MAC addresses
  * Switches keep track of MAC addresses and the ports they are on
  * Will forward packets to the appropriate port based on MAC
* Routing is Layer  3
  * Build table of Network IDs and the IP of the next router in that direction
  * Inspects packets for NETID of IP Address and forwards to next router on the way
  * DOES NOT NEED TO KNOW THE WHOLE PATH - JUST THE NEXT ROUTER

Routing Tables

* At a minimum, router tables need to have:
  * Network Address: address of a network
  * Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
  * Next hop: Address of neighboring router
  * Interface:
* May also contain other data like distance and preference if there are more than one entries for some route
* Default Route - Gateway of Last Resort
* Routers can also add a Default Route to their table
* This route will be used by default if the destination network is not in the table
* This is commonly used to send all Internet traffic to ISP
* That way, routers on a network like Champlain only need to know the internal Champlain network addresses
* All other networks can be sent to the ISP

How Routing Tables are built

* Direct Connection: 
  * Auto added
* Static:
  * Network admins can type them in the router config
  * Does not scale well
* Dynamic
  * Use Protocols so that routers can send routing table information to their neighbors (More on this later)

### Labs
* [Lab 4-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-4%E2%80%901)
* [Lab 4-2](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-4%E2%80%902)
* [Lab 4-3](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-4%E2%80%903)
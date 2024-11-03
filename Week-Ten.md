# Week Ten
## 10-29-24
Intro to Dynamic Routing -
How are Routing Tables Built
* Static
   * Net admins can type them into router config
   * Does not scale well
* Dynamic
   * Use protocols so that the routers can send routing table information to their neighbors

Why Use Routing Protocols
* Imagine creating static routes for big networks
   * Have to manually add statements on every router
* Routing protocols allow routers to "talk" to each other
   * Dynamic/automatic creation of tables

Routing Protocols
* Routing protocols are just that - protocols
* Routers use protocols to send packets to one another about networks and how to access them
* Routers use the info to build their routing tables

RIP as a Routing Protocol
* Routing Information Protocol
* Routers use “routing protocols” to exchange routing information with each other
   * IGP is used to refer to the process running on routers inside an organization's network
   * EGP is used to refer to the process running between routers bordering directly connected ISP networks

What Is an IGP?
* Interior Gateway Protocol
   * Within an org
   * Carries information about internal infrastructure prefixes
   * Widely used IGPs
      * RIPv2
      * OSPF
      * ISIS

What Is an EGP
* Exterior Gateway Protocol
   * Used to convey routing information between Orgs
   * Decoupled from the IGP
   * Currently widely is EGP is BGP (Border Gateway Protocol

Why do we need an EGP
* Scaling to large networks
   * Hierarchy
   * Limit scope of failure
* Define Administrative Boundary
* Policy
   * Control reachability of prefixes
   * Merges separate orgs
   * Connect multiple IGPs

Dynamic IGP Types
* Distance Vectors - like RIP v2
   * Routers send out broadcasts/multicasts with their routing table
   * Other routers listen, and update their tables accordingly
   * Typically send tables every 30-60 seconds
   * Routing preference based on Hops
   * Very easy to config
   * Noisy

Configuring RIPv2
* On CISCO Routers, config RIPv2 is pretty simple
   * Enable RIP
   * Instruct the router to use RIPv2 with the version 2 command
   * Telling RIP which connected networks to advertise by using one or more network commands

Link State IGP
* Alternate to Distance Vector protocols like RIP
* More popular method for IGP
* Routers figure out who their neighbors
* After initial convergence - only send Hello’s and Link State updates with changes
* Uses more advanced route-selection metrics
* Open Shortest Path First (OSPF) is most popular IGP
* You will cover OSPF more in future classes

### Labs:
* [Lab 10-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-10%E2%80%901)

## 11-1-24
* Intro to DHCP
* Dynamic Host Configuration Protocol
   * Assigned a pool or range of IP addresses, as hosts enter the network and assigns those hosts with IP addresses
   * What network configuration info does a client need to communicate on the network
      * IP Address
      * Subnet mask
      * Default Gateway
      * DNS Server Address
* Are you entering that info when you connect to a cafe’s wi-fi?
* No, DHCP is a protocol that will assign that info
* DHCP - Used to dynamically (automatically) assign IP addresses to host
   * Also includes additional network configuration
* DHCP Servers - Run a service to assign and track IP addresses

How Does DHCP Work
* Based on your knowledge of networking -  how do you think DHCP works?
   * Remember, client has no IP configuration yet
   * It does not know what network (subnet) it is on
   * So what does it do?
   * A call into the wild

DORA - The UP Config Importer?
* The steps to receive an IP config from a server are often referred to as DORA

DHCP Init Operations
* DHCP Init Operations fall into four phases
   * Discover: Client attempts to discover a DHCP server
   * Offer: IP lease offer from server to client
   * Request: Client requests to use IP lease sent by server
   * Acknowledgement: Server sends acknowledgement to client that lease was accepted
* These stages are often abbreviated as DORA

Why 4 Steps (DORA) Instead of 2 (DO)
* Why does DHCP require a four step process?
* Why not just?
   * I need an IP address (Discover client to server)
   * OK - here you go (Offer - server to client)
* Because
   * Multiple DHCP servers to redundancy
   * With just DO, an attacker could spoof a lot of DHCP requests

DHCP Leases
* DHCP assignments are only valid for certain period of time - called the “lease time”
* Clients must “renew” their IP address with the DHCP server if they want to keep using it
* Presents systems from

So, How Long Should DHCP Leases Last?
* It depends
   * How frequently do clients join and leave subnet
      * Wireless v. Dining Hall
   * Highly static subnets could have lease times in hours or days
      * Like labs
      * Reduces broadcast traffic and potential address changes on client
   * Highly dynamic subnets could have lease times in minutes
      * Like dining hall
      * Prevents server continuing to hold leases long after client has left the network

DHCP: Renewal & Rebinding
* Operations
   * Init (DORA)
   * Renewing: Process to clients to request continued use (renewal) of its lease
   * Rebinding: If client does not hear back from the original DHCP server - will broadcast a request (Rebind) to see if another DHCP server will let it use the same IP

DHCP in NET-215/250
* Learn & Configure

### Labs:
* Lab 10-2 [More RIP Routes]
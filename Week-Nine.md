# Week Nine
## 10/22/24
Notes:

Final Project Outline
* Can be bullet points
* 3-5 credible references
   * Academic articles
   * Cisco documentation
   * Academic books
   * MLA 9 format
   * Treat as annotated bibliography?
* Final paper is no more than 4 pages worth of content (not including citations)
* My project is on Mydoom Worm

Intro To Static Routing -
Why Routing
* Routers are devices that transfer packets between different networks
* Having no routers is like having no post offices
* Routers will inspect layer 3 header of packets
* Makes decisions based on the IP address information in the packet
* You need routing protocols setup for routers to connect to each other

Examples with Simpler Addressing
* See slides for visual example
Switching And Routing Tables
* Switching is Layer 2
* Routing is Layer 3

Routing Tables
* Needs four things
   * Network address
   * Subnet mask
   * Next hop
   * Interface
* May also contain other data like preferences

Switching and Routing Tables
* See slides for visual example

How Are Routing Tables Built
* Static
   * Net. Admins can type them into the router configuration
   * Does not scale well - imagine having to do that for 100’s of networks for dozens of routers
   * Focus of this week!
   * Was developed first
* Dynamic
   * Use protocol so that the routers can send routing table information to their neighbors
   * We will cover these in future labs
   * Used more often
   * RIP is an example of this

Static Route Example
* See slides for visual example

## 10/25/24
Notes:

* No notes recorded for that day

### Labs:
- Lab 9-1 [Static Routes]
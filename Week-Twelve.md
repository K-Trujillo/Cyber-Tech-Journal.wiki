# Week Twelve
## 11-12-24
Announcements:
* Guest Speaker Monday
* Review on Friday 15th

Notes:
* Intro to Wireless Networking
* A typical computer network uses twisted pair and fiber optic cable to interconnect the LANs. Another media competing for use in higher [slides]
* Benefits of Wireless Networks
* Increased mobility and collaboration
* Easier network expansion
* Installation Speed and Simplicity
* Scalability
* Cost effective media in areas that are difficult or too costly to wire
* IEEE 802.11 Standard
* Institute of ELectrical and Electronics Engineers
* The IEEE 802.11 wireless LAN standard defines the following:
* Slides
* Physical Layer Technologies
* DSSS
* FHSS - Frequency
* OFDM
* Infrared
* Wireless Standards
* How far can the wireless signal reach
* How… [slides]
* Can think of standards differentiators like cars
* Car metaphor in slides
* Wireless Standard Name Changes
* 802.11 naming conventions are being phased out
* Informally
* WiFi 1 is 802.11b
* Wireless Management Protocols
* Authentication - Determining if someone is who they say
* Association - Allocating resources to a device
* Data Delivery - Ensure data gets to designation
* Privacy - Encryption
* Access Points
* The access point is a transmit/receiver unit (transceiver) that interconnects data from the wireless LAN to the wired network
* SSID
* Service Set Identifier
* Essentially the “name” of the wireless network
* Think “Student”
* SSIDs used to identify what wireless data traffic is allowed to connect to the network
* SLIDES
* SSIDs are like VLANs for Wireless LANs
* WI-FI Channels
* As more and more entities are adding Wifi capabilities
* The available bandwidth becomes more crowded
* And the importance of finding a clear channel grows
* Wi-Fi Interference
* Rember
* Wireless devices [SLIDES]
* Wi-Fi Channels
* Wifi channels operate primarily… [SLIDES]
* Really only 3 channels are available
* Wi-Fi Channel Placement
* Site Surveys: Help Admins configure AP channels
* TamoGraph Site Survey
* Wi-Fi Security
* Wi-Fi Protected Access (WPA2)
* Provide Authentication
* Encryption
* Wi-Fi Security - Authentication
* WPA2 Authentication
* Pre-Shared Key (PSK): Password set for the SSID
* Enterprise: Integrated with organization directory
* Managing AP - Methods
* Direct Control
* Standalone AP’s that are configured independently
* AKA “Fat AP”
* Controller-Based
* Think AP
* Cluster
* Controller-Less


## 11-15-24
Notes:

* Network Defense and Intrusion Prevention
* Cyber-Attack Method
* What do you all think the steps of a cyber-attack are
* Step: Reconnaissance - Find the targets
* Step 2: Probe - Find the vulnerabilities
* Step 3: Exploit - Take advantage of the vulnerabilities to successfully [slides]
* Let’s Recon Champlain
* What can we find out using simple methods
* Info abt Champalin domain registration
* Info abt Champlain registered IP addresses
* Whose accounts might be useful
* What vendors does Champlain use for software and hardware
* Target people with high access to information or permissions
* Recon Activity: Domain Registration (Expansion)
* ICANN
* Organizations must register domain names
* What info can you find out about Champlain from researching champlain.edu (Domain Whois)
* IANA
* Divided into 5 regions
* AfriNIC
* APNIC
* ARIN
* LACNIC
* RIPE
* Each region has a whois services
* What info can you find out about Champlain’s IP addresses  (Advanced Search - Organization)
* Network Based Defenses
* Network Defense techniques
* Access control
* Firewalls
* Intrusion Detection
* Intrusion Prevention
* Network Based Defenses: Access Control
* How is the system connected to the network?
* Not connected to any network
* Best defense
* On a private network
* Highly secure environments may run separate networks
* On the internet?
* Routers - devices that “route” traffic between different networks (think Post Office)
* Can create routing rule to control which networks can communicate
* Can create Access Control Lists (ACLs) to drop certain types of traffic
* Spoofed addresses
* Certain protocols
* Network Address Translation
* Using private IP addresses internally and translating to “public” IP’s when communicating on the internet
* Private IP Addresses
* Organizations use private addresses on the local network
* Router translates private to public IP’s and keeps track of translation in a table
* Network Based Defenses: Firewalls
* Admin
* Layer 4 firewalls
* Rules based on Layer 3
* IP Addresses of both internal and external computers
* And Layer 4 “Port numbers”
* Layer 7 - Application Firewalls
* Newer firewalls
* Can inspect entire packet - including the data
* Can set rules on layers 3 and 4 plus
* Info in the data such as URLs
* Particular applications, regardless of ports
* Network Based Defenses: Intrusion Prevent
* Intrusion Detection Systems (IDS):
* Monitor network traffic for patterns that look like cyber attacks
* Intrusion Prevention System (IPS):
* Network Based Defenses: Signature based
* Signature based IPS
* Inspects packets
* Looks for known-bad activity
* Network Based Defenses: Reputation Based
* Reputation based IPS
* Maintains a list of “bad” IP addresses and domain names
* Network Based Defenses: Anomaly Based
* Anomaly based IPS
* Inspects “traffic flows”
* Can detect “anomalous” abnormal activity and can block hosts if they are misbehaving
* Stealthwatch Anomaly IPS
* Stealthwatch
* Anomaly-based IPS
* Palo Alto Layer 7 Firewall
* Signature based
* Reputation blacklist
* As a firewall
* But also IPS
* Network Based Defenses: Other
* VPN
* Secure Wireless
* The CIA Triad and Network Security
* Confidentiality
* Can be breached by eavesdropping/sniffing network transmissions
* Can be protected by
* Securing physical access
* Encryption
* Availability
* Keeping critical systems online and responsive
* Denial of service attacks are a common network attack
* Amplification Attack Prevention 
* Configure services correctly!
* Restrict the types of queries and from whom
* Use firewalls as added defense
* You will learn more in your cybersecurity classes
* Troubleshooting Methodologies
* What is troubleshooting?
* What do you think are the stages of troubleshooting?
* Process
* Diagnosis
* Gather information
* Analyze
* Eliminate possible causes
* CompTIA Six-Step process
* Example
* Light in the kitchen isn’t working - What would you do?
* Gather information
* Are other devices in the kitchen working?
* Observe anything unusual?
* Analyze
* Eliminate
* Hypothesis
* Test Hypothesis
* Solve the problem
* 6 Troubleshooting Approaches
* The top-down approach
* The bottom-up approach
* Divide and Conquer
* Top Down
* Find the highest OSI…
* [slides]


### Labs
* [Lab 12-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-12-1)
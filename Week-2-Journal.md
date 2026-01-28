# Week 02
## Topic: Active Recon
This week we went over introductions and introduced the topic of Active Reconnaissance

## Labs/Assignments:

* Activity 2.1 - Host Discovery
* Assignment 2.1 - Port Scanning 1
* Assignment 2.2 - Port Scanning 2

## Notes:

* Active Recon/Scanning
* Scanning Goals
   * Looking for specific systems and applications to target
      * Finding live hosts
         * ICMP and/or TCP/UDP network scans
      * Finding open ports on live hosts
         * TCP/UDP port scans
      * Gather information about firewalls and IDS/IPS
         * Examining results and output from scanning tools
* Finding Live Hosts
  * ICMP - internet Control Messaging Protocol
* Ping Sweep
   * Scanning Methods using ICMP to look for live hosts across entire networks
      * Pros
         * Simple and can be an effective first pass to enumerate live hosts
      * Cons
         * Noisy and can be obvious to system defenders
         * Many network security devices block ICMP
         * Not all systems respond to an echo request
* TCP/UDP scanning
* NMAP
   * Nmap can potentially determine
      * The computers that are active on the target network
      * Listening to ports
      * What service is running on those ports
      * Operating system (meh)
      * User credentials
* NMAP Default Scan
   * Nmap does discovery with
      * An ICMP echo request
      * A TCP SYN packet to port 443
      * A TCP ACK packet to port 80
   * Then performs a 1000 port scan
   * -sS Syn Scan
   * -T3 normal timing
   * Standard output (to monitor)
   * Simple port mapping to a list of service
* NMAP SYN Scan
* NMAP TCP Connect
   * -sT Connect scan
      * TCP connect scan can often be used to gather more info about the target
* NMAP UDP Scan
   * -sU UDP scan (need to be root to execute)
   * UDP scans expect to receive replies back from systems that have tested ports closed
* NMAP “Flag Scans”
* NMAP Scan Types
* NMAP Port Options
   * Use the -p switch
      * -p <port ranges> (only scan specific ports)
   * When scanning a combination of protocols
   * The qualifier lasts until you specify another qualifier
   * For example, the arg -p U:53,111,137,T:21-25,80,139,8080 would scan UDP ports as well as the listed TCP ports
* Host Discovery v. Port Scanning
* ARP Ping-Host Discovery
   * On the local subnet- nmap will do “arp pings”
* Port Scan with only NMAP
* NMAP Timings
   * Anomaly-Based Firewalls/IPS;s can block IP addresses if thresholds are exceeded
* NMAP Service and Version Detection
   * Simply identifying that a port is open is useful - but understanding what service is running on that port is more beneficial
* NMAP OS Fingerprinting
   * NMAP can also do remote OS detection using TCP/IP stack fingerprinting
   * Performs dozens of tests
   * NMAP compares the result to its nmap-os-db database of…
* Xfreerdp3
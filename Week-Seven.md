# Week Seven
## 10/9/24
Notes:
Announcements
* Midterm next Tuesday
* Review next Friday
More on Subnetting
* Subnetting Example
   * Subnets for Campus
   * Determining Valid Host Ranges
Determining Host Ranges
* Valid ranges for Host IPs
What is the Network Address for the Following?
* So, can a /23 subnet ever have an odd number in the Network address?
   * NO! Because that will always mean there is a “1” in the Host ID
VLSM Tables - Knowing the Increments
* As we see w/ /23, there are certain patterns that can help us figure out the network addresses
   * /23 - 3rd octet increment of 2 (always even)
Subnetting Patterns

Private IP’s and Modern Networks
* IPv4 “exhaustion”
   * All IPv4 addresses have been assigned by IANA
   * Most of the organizations have their own limited Public IP addresses or get some from their ISP
   * Organizations typically have more systems than public IP’s so-
* Must use Private IP Ranges for internal systems
   * 10.0.0.0/8
   * 172.16.0.0/12
   * 192.168.0.0/24
* Private IP ranges are NOT routable on the Internet
* Champlain Example
   * Champlain has 216.93.144.0/20
   * Those IP’s are used on some subnets
   * But lab subnets use 192.168.0.0/24 (Skiff & Foster)
   * Wireless and some other subnets use
   * NAT (Network Address Translation)
Subnet Design Example
* An organization is using the 172.16.0.0 private address space
* How would you design the network for the 5 subnets?
   * What subnet mask for each?
      * Central Campus (800 hosts): /22
         * 172.16.4.0
      * East Campus (325): /23
         * 172.16.8.0
      * West Campus (325): /23
         * 172.16.10.0
      * West Lab (50): /26
         * 172.16.12.0
      * East Lab (50): /26
         * 172.16.12.64
   * Determine the network addresses & Determine the host ranges
      * Central Campus (800 hosts):
         * First - 172.16.4.1
         * Last - 172.16.7.254 (subtract 2 for last usable)
         * Broadcast - 172.16.7.255
      * East Campus (325):
         * First - 172.16.8.1
         * Last - 172.16.9.254
         * Broadcast - 172.16.9.255
      * West Campus (325):
         * First - 172.16.10.1
         * Last - 172.16.11.254
         * Broadcast - 172.16.11.255
      * West Lab (50):
         * First - 172.16.12.1
         * Last - 172.16.12.62
         * Broadcast - 172.16.12.63
      * East Lab (50):
         * First - 172.16.12.65
         * Last - 172.16.12.126
         * Broadcast - 172.16.12.127

### Labs:
- [Lab 7-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-7%E2%80%901)

## 10/9/24
Notes:
* No new notes; preparing for midterm 10-15-2024
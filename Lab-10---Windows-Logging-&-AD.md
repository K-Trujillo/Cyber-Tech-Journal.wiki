# Lab 10
## Lab Description:
Windows Logging & AD

## Useful Commands:

**Ubuntu:**

**Rocky:**

**VyOS:**
- Example to use port groups
```
# 1. Create the port group
set firewall group port-group [PORT GROUP NAME] port '80'
set firewall group port-group [PORT GROUP NAME] port '443'
set firewall group port-group [PORT GROUP NAME] port '8080-8085'
set firewall group port-group [PORT GROUP NAME] description 'Web server ports'

# 2. Reference the group in a firewall rule
set firewall ipv4 name [RULE NAME] rule [RULE NUMBER] action 'accept'
set firewall ipv4 name [RULE NAME] rule [RULE NUMBER] protocol 'tcp'
set firewall ipv4 name [RULE NAME] rule [RULE NUMBER] destination group port-group 'WEB-PORTS'

# 3. Apply the ruleset to an interface (But we already have existing rulesets so we don't need to do this)
set interfaces ethernet eth0 firewall in name '[RULE NAME]'
commit
```
- List of ports to open (I think):
   - TCP: 135, 389, 636, 3268, 3269, 53, 88, 445, 1024-65535, 3389 (3389 is for RDP)
   - UDP: 88, 53, 123, 389, 464

## Tips:
- Vyos Port Groups: https://docs.vyos.io/en/latest/configuration/firewall/groups.html#port-groups
- Port reference 1: https://www.manageengine.com/products/ad-manager/blog/active-directory-firewall-ports.html
- Port reference 2: https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements
- Port reference 3: https://serverfault.com/questions/592579/joining-to-a-windows-domain-what-ports-are-needed
- Stalk other people's Githubs to compare your config to; this can sometimes be helpful when stuck with VyOS

## Issues Encountered:

I had an issue originally trying to figure out which port groups to add to my port group for TCP and UDP to join to a domain through VyOS. I had found out how to add in port groups, but I wasn't sure which ports were the right ones until I consulted a friend about it. Once I added the port groups in and updated the firewall, I was able to successfully add WKS01 to the domain. However, I had another issue getting RDP to work correctly. I tried adding in port 3389 for RDP in multiple places in both firewalls, but I still wasn't able to get it going. Unfortunately, I ran out of time to figure it out. However, if I was able to get the firewall rule correctly, I would be able to RDP between WKS01 and MGMT02.
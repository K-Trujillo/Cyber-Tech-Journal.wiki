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
   - TCP: 135, 139, 389, 464, 3268, 3269, 3389 (3389 is for RDP)
   - UDP: 88, 135, 138, 445, 53

## Tips:
- Vyos Port Groups: https://docs.vyos.io/en/latest/configuration/firewall/groups.html#port-groups
- Port reference 1: https://www.manageengine.com/products/ad-manager/blog/active-directory-firewall-ports.html
- Port reference 2: https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements
- Port reference 3: https://serverfault.com/questions/592579/joining-to-a-windows-domain-what-ports-are-needed

## Issues Encountered:
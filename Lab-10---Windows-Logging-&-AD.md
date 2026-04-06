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
set firewall group port-group WEB-PORTS port '80'
set firewall group port-group WEB-PORTS port '443'
set firewall group port-group WEB-PORTS port '8080-8085'
set firewall group port-group WEB-PORTS description 'Web server ports'

# 2. Reference the group in a firewall rule
set firewall name WAN-IN rule 10 action 'accept'
set firewall name WAN-IN rule 10 protocol 'tcp'
set firewall name WAN-IN rule 10 destination group port-group 'WEB-PORTS'

# 3. Apply the ruleset to an interface
set interfaces ethernet eth0 firewall in name 'WAN-IN'
commit
```
- List of ports to open (I think):
   - TCP: 135, 139, 389, 464, 3268, 3269
   - UDP: 88, 135, 138, 445, 53

## Issues Encountered:
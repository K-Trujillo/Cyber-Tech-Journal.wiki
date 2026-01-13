# Lab 1.1
## Lab Description:
Routing & DMZ

## Useful Commands:

**Ubuntu:**
* `passwd`: Changes password for the user
* `sudo adduser [USERNAME]`: Adds a new user
* `sudo usermod -aG [GROUP] [USERNAME]`: Modifies a user and adds them to a group (ex: usermod -aG sudo kristel)
* `su [USERNAME]`: Login as that Linux user
* `sudo hostnamectl set-hostname [HOSTNAME]`: Sets the host machine's name to that defined in the command
* `ip a`: Displays the ip for the host machine

**VyOS:**
* Configure - Change the running configuration
* Commit - Apply running changes
* Save - Allow committed changes to persist after reloading
* Exit - Leave configuration
* `set system host-name [HOSTNAME]`: Change VyOS hostname
* `show interfaces`: Shows interfaces for the machine
* `delete interfaces ethernet [ETHERNET] address dhcp`: Removes DHCP configurations in the selected interface
* `set interfaces ethernet [ETHERNET] description [DESCRIPTION]`: Adds a description to the given interface
* `set interfaces ethernet [ETHERNET] address [IP ADDRESS/MASK]`: Sets the IP address and subnet mask for the given ethernet connection
* `set protocols static route 0.0.0.0/0 next-hop [DEFAULT GATEWAY]`: Begins static routing to the default gateway
* `set system name-server [DEFAULT GATEWAY]`: Sets the name-server to the given IP address

**RockyOS**

[Lab03 Linux - SYS-255](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit?tab=t.0#heading=h.4t7nt7wg2rro)
* `nmtui`: Brings up a GUI to change system host name and IP addresses

## Issues Encountered:
Ethernet disconnected when testing IP address, had to switch to wired connection to add in the IP address, netmask, gateway and DNS manually.
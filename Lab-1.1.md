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

**RSyslog**

Server:
* `firewall-cmd --zone=public --add-port=514/tcp --permanent`: Adds TCP port 514
* `firewall-cmd --zone=public --add-port=514/udp --permanent`: Adds UDP port 514
* `sudo dnf install rsyslog`: Installs RSyslog (if it's not installed - remember to enable and start it!)
* `systemctl status rsyslog`: Checks the status of RSyslog
* `systemctl restart rsyslog`: Restarts rsyslog
* `sudo ss -tulpn | grep "514"`: Checks to see if RSyslog is listening to TCP port 514
* `/etc/rsyslog.conf`: Used to edit RSyslog's configs. Uncomment UDP and TCP reception to receive RSyslog messages over ports

Client:
* `/etc/rsyslog.d/[FILE NAME].conf > user.notice @[IP ADDR]`: User=Syslog facility, notice=syslog priority, @=UDP/@@=TCP, [IP ADDR]=Remote Syslog Server

## Issues Encountered:
Ethernet disconnected when testing IP address, had to switch to wired connection to add in the IP address, netmask, gateway and DNS manually.
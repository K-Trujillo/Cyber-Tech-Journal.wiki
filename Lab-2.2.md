# Lab 02
## Lab Description:
Timezones & Logging

## Useful Commands:

**Ubuntu:**
* `date`: Shows the date for the system
* `logger -t test [MESSAGE]`: Creates a test logger that produces the message for logging (also works for Redhat systems)
* `sudo cat /var/log/syslog`: Shows logs for Ubuntu linux
* `sudo nano /etc/rsyslog.conf`: Allows the user to edit the rsyslog config
   * Disable/comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat` for increased fidelity & timezone info!

**Rocky:**
* `sudo cat /var/log/messages`: Shows logs for Rocky linux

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

## Tips
**How to Install Google Remote Desktop:**
* Link [Here](https://champlain.instructure.com/courses/2616664/assignments/40127546?module_item_id=122443151)

## Issues Encountered:
Ethernet disconnected when testing IP address, had to switch to wired connection to add in the IP address, netmask, gateway and DNS manually.
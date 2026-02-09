# Lab 3.1
## Lab Description:
Routing & DMZ

## Useful Commands:

**Windows:**
* `net user [USERNAME] [PASSWORD] /add`: Adds a new user
* `net localgroup [GROUPNAME] [USERNAME] /add`: Adds the user to the group

**Ubuntu:**

Netplan:
* `/etc/netplan/50-cloud-init.yaml`: The config file for setting up connectivity
   > * network:
   > * ethernets:
   > * ens18:
   > * dhcp: no
   > * addresses:
   >   * `-` [IP ADDRESS]/[SUBNET MASK]
   > * routes:
   >   * `-` to: default
   >   * via: [GATEWAY ADDRESS]
   > * nameservers:
   >   * addresses: [GATEWAY ADDRESS, ..]
   > * version: 2
* `sudo netplan apply`: Applies configurations made

**VyOS:**
* `set protocols rip interface [INTERFACE NAME]`: Sets RIP for the selected interface
* `set protocols rip network [IP ADDRESS]/[SUBNET MASK]`: Sets RIP for the network address
* `delete system syslog remote [IP ADDRESS]`: Deletes the syslog for that remote server
* `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`: Shows all firewall configurations and outputs them to the console.


## Issues Encountered:
I encountered various connectivity issues regarding to DNS during this lab. Most of the time, I had either incorrectly configured DNS or skipped a step. To remedy this, I went back to my prior tech journal entries and carefully re-inputted the information, as well as restarting the VMs to apply the changes.
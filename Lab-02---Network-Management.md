# Lab 02
## Lab Description:
In this lab, we set up SNMP services using pfSense, configuring nmon01 as the SNMP client with web01 as the server.

## Useful Commands:

* `dnf install nslookup`: Installs nslookup on the machine
* `dnf install tcpdump`: Installs tcpdump on the machine
* `dnf install net-snmp-utils`: Installs SNMP (client) on the machine
* `dnf install net-snmp-utils net-snmp`: Installs SNMP (server) on the machine
* `snmpwalk -Os -c [Community String] -v2c [machine name or IP] system`: Outputs the SNMP values from the inputted machine (ensure that the machine name and/or IP is correct)
* `nslookup [IP Address]`: Shows the DNS information for an IP address
* `/etc/snmp/snmpd.conf`: The default server configuration for snmp:
   * > `com2sec myNetwork [NET IP] [Community String] | group myROGroup v2x myNetwork | view all included .1 80 | access myROGroup "" any noauth exact all none none`
* `systemctl [enable/start] snmpd`: Enables and starts SNMP
* `firewall-cmd --permanent --add-port=161/tcp`: Adds TCP port 161 to the firewall
* `firewall-cmd --permanent --add-port=161/udp`: Adds UDP port 161 to the firewall
   * Ensure that you restart the firewall after making any changes!
* `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`: Allows the user to do remote management on another Windows machine
* `snmpwalk -Os -c SYS265 -v2c [Machine Name/IP] | wc -l`: Gets how much SNMP information is available from an SNMP query
* `sudo tcpdump -i [port name] port [port #] -c10 -AAA`: Dumps the tcp information between two machines sending packets to each other on port 161 through the machines specified port.

## Issues Encountered:
I had to install nslookup and tcpdump on nmon01 and web01 respectively as they were not installed natively on those VMs. As well, web01's connectivity went down one evening over the weekend where it could not ping outside of the domain, and wks01's firewall prevented web01 from pinging it.

### Tip:
* Always check the connectivity of your VMs regularly!

## Setup Notes:

* When setting up remote management, go to the Windows VM you want to manage and enable remote management on it (command shown above).
* If you're having issues with nslookup not showing the correct DNS information after changing it on a different machine, remember to flush the DNS cache

## Research Topics:

* TCP Dump: [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html)
* pfSense SNMP: [SNMP](https://docs.netgate.com/pfsense/en/latest/services/snmp.html)
* Remote Management: [Configure remote Management in Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/configure-remote-management-in-server-manager)
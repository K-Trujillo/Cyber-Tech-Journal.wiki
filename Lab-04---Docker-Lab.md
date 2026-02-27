# Lab 02
## Lab Description:
In this lab, we set up SNMP services using pfSense, configuring nmon01 as the SNMP client with web01 as the server.

## Useful Commands:

* `dnf install nslookup`: Installs nslookup on the machine

## Issues Encountered:


### Tip:
* Always check the connectivity of your VMs regularly!

## Setup Notes:

* When setting up remote management, go to the Windows VM you want to manage and enable remote management on it (command shown above).
* If you're having issues with nslookup not showing the correct DNS information after changing it on a different machine, remember to flush the DNS cache
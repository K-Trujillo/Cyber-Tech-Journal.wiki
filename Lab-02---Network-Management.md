# Lab 02
## Lab Description:
In this lab, we set up SNMP services using pfSense, configuring nmon01 as the SNMP client with web01 as the server.

## Useful Commands:

* `dnf install nslookup`: Installs nslookup on the machine
* `dnf install tcpdump`: Installs tcpdump on the machine


## Issues Encountered:
I had to install nslookup and tcpdump on nmon01 and web01 respectively as they were not installed natively on those VMs. As well, web01's connectivity went down one evening over the weekend where it could not ping outside of the domain, and wks01's firewall prevented web01 from pinging it.

### Tip:
* Always check the connectivity of your VMs regularly!

## Setup Notes:

* When setting up all the vms, ensure that all of them are configured correctly, especially down to the port model.
* Remember and/or write down your passwords; create a secure yet memorable password.

## Research Topics:

* TCP Dump: [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html)
* Installing AD with CLI:
  * [Configure a Server Core](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig)
  * [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
* Get-DnsServerResourceRecord: [[Get and delete DNS A and PTR records via PowerShell](https://rcmtech.wordpress.com/2014/02/26/get-and-delete-dns-a-and-ptr-records-via-powershell/)](https://rcmtech.wordpress.com/2014/02/26/get-and-delete-dns-a-and-ptr-records-via-powershell/)
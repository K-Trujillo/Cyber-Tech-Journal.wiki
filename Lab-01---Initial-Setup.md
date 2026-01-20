# Lab 01
## Lab Description:
In this lab, we set up the various virtual machines in Proxmox and joined them to our local domain (kristel.local for me).

## Useful Commands:

* `Whoami`: Displays the workstation's name
* `hostname`: Displays the name of the user
* `SConfig`: Pulls up the SConfig CLI for editing server settings
* `Get-AdComputer -Filter *`: Shows all of the connected machines in the domain


## Issues Encountered:
Originally, while first setting up wks01, I was unable to connect to the internet. I had to switch fw01 from VirtlO to Vmware vmx. This allowed me to access the internet on wks01 to continue the lab.

### Tip:
* Intel E1000 is very reliable in terms of port model!

## Setup Notes:

* When setting up all the vms, ensure that all of them are configured correctly, especially down to the port model.
* Remember and/or write down your passwords; create a secure yet memorable password.

## Research Topics:

* Joining to domain: [Learn Microsoft](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain?tabs=cmd&pivots=windows-server-2025)
* Installing AD with CLI:
  * [Configure a Server Core](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig)
  * [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
* Get-DnsServerResourceRecord: [[Get and delete DNS A and PTR records via PowerShell](https://rcmtech.wordpress.com/2014/02/26/get-and-delete-dns-a-and-ptr-records-via-powershell/)](https://rcmtech.wordpress.com/2014/02/26/get-and-delete-dns-a-and-ptr-records-via-powershell/)
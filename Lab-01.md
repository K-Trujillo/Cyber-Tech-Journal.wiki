# Lab 01
## Lab Description:
In this lab, we set up the workstation environment for Windows in vSphere vCenter.

## Useful Commands:

* `Whoami`: Displays the workstation's name
* `hostname`: Displays the name of the user
* `ping`: Allows the user to ping IP addresses
* `ping -n`: Ping command for PowerShell
* `ipconfig`: Displays the ip and mac configurations for a device
* `ipconfig/all`: Displays more info about the configs for a device
* `Test-Connection -ComputerName [domain name] -TraceRoute -Hops [number of hops]`: Specifies how many hops the user wants to do when running Tracert in Windows PowerShell. Replace [domain name] and [number of hops] with the desired information

## Issues Encountered:
At the start of the lab, the workstation VM would not load. Afterwards, I was completely locked out of all the VMs available on vSphere. I was able to gain access again and encountered another issue regarding setting up the ethernet for the workstation. That issue was resolved as the IP for the workstation was not on the correct network which was preventing it from accessing the internet.
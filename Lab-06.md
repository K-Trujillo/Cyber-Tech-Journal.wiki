# Lab 06
## Lab Description:
In this lab, we set up a file sharing server and created a group policy to link the file server to a mapped drive to users and computers in the Sales Users group.

## Useful Commands:

* `netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes`: This command when run in Windows CMD or PowerShell opens up and enables the firewall for the File Server
* `more [directory/file]`: Similar to cat on Linux, this shows the contents
* `gpresult /r`: Shows the user settings including the policies applied to the user
* `gpupdate /force`: Forcibly updates the group policies

## Issues Encountered:
During the last deliverable for the lab, I encountered an issue where the group policy .
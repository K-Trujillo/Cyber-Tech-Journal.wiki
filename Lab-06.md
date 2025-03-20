# Lab 06
## Lab Description:
In this lab, we set up a group policy to add a file sharing server to users and computers added to newly created Sales Users group.

## Useful Commands:

* `netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes`: This command when run in Windows CMD or PowerShell opens up and enables the firewall for the File Server
* `more [directory/file]`: Similar to cat on Linux, this shows the contents
* `gpresult /r`: Shows the user settings including the policies applied to the user
* `gpupdate /force`: Forcibly updates the group policies

## Issues Encountered:
No issues were encountered during the setup of the assignment.
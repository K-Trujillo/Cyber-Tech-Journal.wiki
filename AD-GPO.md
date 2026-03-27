# Lab AD-GPO
## Lab Description:
In this lab, we installed FDS and used a Group Policy to install an application across different Windows systems. We also used Powershell to manage OUs and objects within the AD.

## Useful Commands:

* `New-ADOrganizationalUnit -Name [DESIGNATED NAME]` -Path "DC=[DOMAIN],DC=[COM]"`: Creates a new OU
* `Get-ADComputer [DESIGNATED NAME]` | Move-ADObject -TargetPath "OU=[OU NAME],DC=[DOMAIN],DC=[COM]"`: Moves a computer to a new OU
* `Get-ADComputer [DESIGNATED NAME] | Move-ADObject -TargetPath "OU=[OU NAME],DC=[DOMAIN],DC=[COM]"`: Moves a computer to a new OU
* `Get-ADUser -Identity [DESIGNATED NAME] | Move-ADObject -TargetPath "OU=[OU NAME],DC=[DOMAIN],DC=[COM]"`: Moves a User to a new OU
* `Get-ADOrganizationalUnit -Identity "OU=[OU NAME],DC=[DOMAIN],DC=[COM]" | Set-ADObject -ProtectedFromAccidentalDeletion:$False -PassThru`: Sets an OU to be prepared for deletion O_O
* `Remove-ADOganizationalUnit -Identity "OU=[OU NAME],DC=[DOMAIN],DC=[COM]"`: Removes an OU

## Issues Encountered:
I encountered a few issues trying to setup file sharing on MGMT for the domain. I couldn't find some of the commands used for setting up DFS, so I had to do some research and do some alternate commands instead. I also had a hard time trying to access the DFS on WKS01, until I realized that I had to put in the file address where the Software directory would be.
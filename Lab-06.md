# Lab 06
## Lab Description:
In this lab, we set up a file sharing server and created a group policy to link the file server to a mapped drive to users and computers in the Sales Users group.

## Useful Commands:

* `netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes`: This command when run in Windows CMD or PowerShell opens up and enables the firewall for the File Server
* `more [directory/file]`: Similar to cat on Linux, this shows the contents
* `gpresult /r`: Shows the user settings including the policies applied to the user
* `gpupdate /force`: Forcibly updates the group policies

## Issues Encountered:
During the last deliverable for the lab, I encountered an issue where the group policy would not apply to the users and computers specified. It turned out that the created group policy had no group added to its security filtering system despite the rest of policy being properly setup. After adding the Sales-Users and Domain Computers group to the security filtering of the group policy, I was able to successfully add the group policy to all users and computers under the Sales-Users group.

## How To Map A File Sharing Server To A Mapped Drive
In order to map a file sharing server to a specific drive, the domain admin must create a new group policy in order to do so.

The steps are as follows:
- Open the Group Policy Manager in your Windows Server Manager.
- In your OU, create a new group policy and give it a detailed name for what it does; do not worry about name length, it must describe what it does!
- Under the `Scope` tab, go to `Security Filtering` and add the groups you wish to apply the group policy for. For this lab, it was Sales-Users and Domain Computers. Remove Authenticated Users from the security filtering.
- Right click the group policy and select the option `Edit`.
- Under `User Configuration`, press the drop-down for `Preferences`, then the drop-down for `Windows Settings`, and go to where it says `Drive Maps`.
- Right click and click `New` -> `Mapped Drive`; this will open the service to add a new mapped drive.
- In the `New Drive Properties` under the `General` tab, set the `Action` option to `Update`. To map the location for the drive, take note of your remote share path and type it in to where it says `Location`; you can optionally add a label to the drive, for the sake of this lab I chose Sales as the label. Select there option where it says `Reconnect` and check the box. Under the `Drive Letter` section, select the option labeled as `Use:` and in the drop-down selection choose the drive which you want to map the file sharing path to.
- Under the `Common` tab in the `New Drive Properties`, check the box where it says `Item-level targeting` and click the button titled `Targeting...`. This will bring you to the Targeting Editor: select where it says `New Item` and scroll down to `Security Group` and click on the option. Once you have added the item, select the item and go to the lower part of the editor to a selection box titled `Group`, click the box labeled as `...` which will bring you to a tab to select the group you want to add the policy. Type in the name of the group you wish to apply the policy to and click the OK button to apply it. Back in the Targeting Editor, click OK again to be sent back to the drive properties and click the `Apply` button to apply the changes and select the OK button to exit out of the drive property manager and back into the Group Policy Manager.
- To ensure that the policy was properly applied, log into a user account that is in your specified group, open up PowerShell and enter in the command `gpupdate /force` to forcibly update the group policies, then type in `gpresult /r` to ensure that the policy was properly applied - it should be under the Applied Group Policy Objects section.
- If all steps were followed correctly, you should be able to see the newly added shared drive under `This PC` and `Network locations`.

Enjoy your newly mapped shared drive utilizing your file sharing service!
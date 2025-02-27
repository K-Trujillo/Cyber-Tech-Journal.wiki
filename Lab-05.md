# Lab 05
## Lab Description:
In this lab, we set up group policies for the wks01 users and groups.

## Useful Commands:

* `gpresult /r`: Shows the user settings including the policies applied to the user
* `gpupdate /force`: Forcibly updates the group policies
* `gpresult /scope computer /r`: Shows the full scope of group policies for that device

## Issues Encountered:
No issues were encountered during the setup of the assignment.

## Assessment Plan:
For the assessment, the plan is to go in order of the labs to recreate the VMS:
- Set up the LAN
   * Cable fw01 with Net Adapter 1 on WAN, Net Adapter 2 on LAN (connect on power on)
   * WAN -> em0, LAN -> em1
   * wks01 Net Adapter 1 on LAN, set hostname to `wks01-[first name]`
   * pfSense password should be easily guessable (hint hint, bring a notepad for passwords)
   * Install Wireshark on wks01
- Set up the firewall
- Set up DNS and ADDS
   * ad01 Net Adapter 1 on LAN
   * Setup password for admin (hint hint, bring a notepad with you)
   * Add Roles and Features in Server Manager -> Active Directory Domain Services -> Add Features -> Active Directory Domain
   * Add the new forest
   * Remember Domain Admin password
   * Add Forward and Reverse lookup zones
   * Create users and add to group (keep track of users and passwords)
   * Set wks01 DNS to 10.0.5.5
   * Join wks01 to the new domain using System Properties -> Change Name or Group
- Set up DHCP through Linux Shell
   * Configure Net Adapter to be on LAN
   * nmtui application video
   * Add dhcp01 to the PTR records
   * Go into ad01 and either log into the dhcp01 server through SSH shell or PuTTY (PuTTY is preferred)
   * Download PuTTY either way and connect to dhcp01 through it
   * Install dhcp services through the shell
   * Write files in either `vi` or `nano` (`vi` is preferred but it bugs out bad with me so use `nano` instead)
   * When adding the firewall, run the `--permanent` tag or else the changes will be reverted
   * Switch wks01 to use DHCP
- Configure DHCP through ad01
   * Add organizations and users through Tools -> Active Directory Users and Computers
   * Add created users to groups (write down usernames and passwords)
   * Add group and user policies and assign them to specified users and groups

Below are a list of resources which include IPs and commands for use:
* [Command List](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Kristel's-Command-Compendium)
* [IP Addresses](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/IP-Addresses)
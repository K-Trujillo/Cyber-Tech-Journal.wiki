# Lab 07
## Assignment Description:
In this assignment, we created a new DHCP server on Windows using fs01 and connecting wks01 to the new DHCP server.

## Useful Commands:

* `ipconfig /all`: Shows the ipconfig of the device but with more detail
* `ipconfig /release`: Releases the current DHCP lease for the device
* `ipconfig /renew`: Renews the DHCP lease for the device based on the DHCP server


## Issues Encountered:
There were no major issues encountered in this assignment

## Configuring Windows DHCP:
In order to configure a DHCP server through Windows, you may go through the following steps to setup your server.

1. In your Windows Server Manager, select the server you wish to install DHCP services on, right click and select `Add Roles and Feature`.
2. In the `Add Roles and Features` Wizard, select the server you want to install the roles on, then select the `DHCP` option.
3. After installing DHCP, click on `Complete DHCP configuration` at the end of the installation process page. Specify the credentials you want to use to authorize the DHCP server in the ADDS.
3. Go over to the `Tools` tab of your Server Manager, and select `Add Roles and Features`.
4. Select the server which the ADDS is hosted on, go over to features and select the drop-down button in front of `Remote Server Administration Tools` which will show the available features under it. Select the drop down for `Role Administration Tools` and install `DHCP Server Tools`.
5. Go to the `Tools` tab again and select `DHCP`; this will open up the DHCP application to edit the settings of the servers you have DHCP installed on.
6. Select `DHCP`, right click to add a server and locate the server that has DHCP services. It should show up at the bottom under `This authorized DHCP server`, and select the option and the server. This will add the server to the DHCP directory which will allow you to view the server and the various services within it, including IPv4, IPv6, leases, and connected devices.
7. Right click the directory titled `IPv4``, and select the `New Scope` option. This will open the New Scope wizard to add a new scope to your IPv4 settings.
8. Enter in the name for the scope, starting and ending IP address, the subnet mask to be used, as well as the lease time.
9. Enter in the router IP/Gateway address and add it to the server settings.
10. At the Domain Name and DNS Server section of the wizard, enter in the parent domain for the DHCP server (it should already be setup for you). Copy and paste the parent domain name to the section titled `Server name:`, and remove the IP listed in the `IP Address:` section. After entering the server name, click on the button titled `Resolve` and re-add the IP address back into the list. It will take some time to resolve, this is normal!
11. Skip the `WINS` section and complete the wizard, this should finish up the process of setting up the DHCP server.
12. In the device where you want to change the DHCP settings for, open up PowerShell and enter in `ipconfig /release`
13. Then enter in the command `ipconfig /renew`
14. After entering both commands, enter in `ipconfig /all` to double check that your device is successfully connected to the new DHCP server.

If all steps were followed successfully, your device should now be able to connect to the new DHCP server and access the Internet! Happy Trails!
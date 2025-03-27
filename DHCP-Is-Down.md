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
5. 
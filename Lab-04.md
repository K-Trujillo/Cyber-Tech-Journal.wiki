# Lab 04
## Lab Description:
In this lab, we used the DHCP configurations from the last lab to have wks01 use DHCP IP settings instead of manually setting the IP.

## Useful Commands:

* `vi`: Allows the user to read and write files (Linux)
* `nano`: Similar to vi, it also allows the user to read and write files (Linux)
* `ipconfig /release`: Releases the current DHCP IP lease for the device (PowerShell)
* `ipconfig /renew`: Renews the DHC{ IP lease for the device (PowerShell)
* `systemctl start dhcpd`: Starts the DHCP service - You have to restart after changing a service config file (Linux)
* `systemctl status dhcpd`: Checks the status of the DHCP service (Linux)
* `systemctl restart dhcpd`: Restarts the DHCP service (Linux)
* `systemctl enable dhcpd`: Enables the service to start at boot - Forgetting this will cause the service to fail on reboot (Linux)
* `firewall-cmd --list-all`: Shows the default firewall that allows DHCPv6 clients and ssh (Linux)
* `firewall-cmd --add-service=dhcp --permanent`: Permanently adds the following ports configured. Failing to do this will cause any changes to be lost on reboot (Linux)
* `firewall-cmd --reload`: Reloads the firewall (Linux)
* `sudo cat /var/log/messages | grep wks01-[name]`: Raises privileges in order to view the associated DHCP logs that contain the name of the workstation and outputs them onto the console. If this doesn't work or the file is missing, below is the command to show the log files (Linux)
* `journalctl | grep wks01-[name]`: Works the same as the above command; outputs the contents of the DHCP log onto the console. Should be used if the above command does not work (Linux)
* `grep [input]`: Searches for the [input] item in a file or directory that matches the name, `egrep` does the same but without being regex sensitive (Linux)
* `sudo nano /etc/dhcp/dhcpd.conf`: Allows the user to edit the DHCPD config file to add or remove lines of code (Linux)
* `default-lease-time [integer]`: Sets the default lease time for a DHCP client, used in the dhcpd.conf file (Linux)
* `max-lease-time [integer`: Sets the maximum length of time for a DHCP client, used in the dhcpd.conf file (Linux)

## A Little More On DHCP
Upon inspecting the DHCP packets, upon running `ipconfig /release` and `ipconfig /renew`, there are 5 packets each with their own information attached to them and what they do: `Release`, `Discover`, `Offer`, `Request`, and `ACK`.
* `Release`: At face value, the packet is being sent out by the device to the DHCP server to release its lease, the source IP being the device (10.0.5.100), and the destination being the server (10.0.5.3), both being part of the 10.0.5.X network. Under the DHCP protocol, there are several parameters that contain extra information (all the DHCP packets subsequent have these params): DHCP Message type which houses the type of message sent (release in this case), DHCP Server Identifier which is the IP of the DHCP server (10.0.5.3 here), Client Identifier which has the MAC address of the client machine, and End which has Option End as its contents.
* `Discover`: When the device is started or restarted, it will send out a DHCP packet searching for any available DHCP servers. In this case, the DHCP server being on the IP address 10.0.5.3.
* `Offer`: After the Discover packet, the DHCP server sends a reply packet to the device with it's IP address as well as an available IP address to lease out to the network.
* `Request`: Once the device receives the offer packet, it sends out another DHCP packet to the network requesting the available lease IP configurations to use.
* `ACK`: Finally, the DHCP server will send a final DHCP packet to the device containing the network configurations requested. These include: IP address, subnet mask, default gateway, DNS server IP, and the lease time for the IP.


## Issues Encountered:
The first issue I encounter in the lab was with running the Linux DHCP console in PowerShell on the ad01 workstation. PowerShell, despite running the console, would not recognize some of the commands I had entered, and was lagging badly trying to run the console. I ended up downloading Putty on ad01 so I could run the Linux console without an issue. The second issue I encountered was trying to use the `vi` command. I was able to use the `vi` command, however, it was very laggy as well and at one point I could not write or enter anything in it despite having `sudo` privileges. To remedy this, I ended up using the `nano` command which allowed me to write in the files with `sudo`. Lastly, during the file part of the lab where we had to enter in the `sudo cat /var/log/messages | grep wks01-[name]`, my workstation could not find the file because both the file and directory did not exist. I tried looking for other directories that may contain the file but had a different, however I could not find anything. After about 3 hours, another student found the solution by using `journalctl | grep wks01-[name]` to output the contents of the file to the console which worked perfectly. Deliverable 4 gave me issues too as I could not find an exact command to change the lease default and maximum time, so I ended up using the `nano` command again to write in the `dhcpd.conf` file to add the default and max time which seemed to work fine.
# List of Helpful Commands From Labs

## Windows
* `Whoami`: Displays the workstation's name
* `hostname`: Displays the name of the user
* `ping`: Allows the user to ping IP addresses
* `ping -n`: Ping command for PowerShell
* `ipconfig`: Displays the ip and mac configurations for a device
* `ipconfig/all`: Displays more info about the configs for a device
* `Test-Connection -ComputerName [domain name] -TraceRoute -Hops [number of hops]`: Specifies how many hops the user wants to do when running Tracert in Windows PowerShell. Replace [domain name] and [number of hops] with the desired information
* `nslookup`: Allows the user to look up DNS to provide IP addresses and domains for any device attached to that domain.
* `ipconfig /release`: Releases the current DHCP IP lease for the device
* `ipconfig /renew`: Renews the DHC{ IP lease for the device
* `gpresult /r`: Shows the user settings including the policies applied to the user
* `gpupdate /force`: Forcibly updates the group policies
* `gpresult /scope computer /r`: Shows the full scope of group policies for that device

## Linux
* `ping -c 1 [domain or IP]`: Ping command for firewall shell
* `ls`: Lists the contents in a directory, can be paired with `-la ~` to view hidden files
* `history | head -n 10`: History displays the history of commands used by the user, with `|` piping `head -n 10` to display the first 10 entries in the list
* `history -c`: Clears the history of the .bash_history file
* `vi`: Allows the user to read and write files
* `nano`: Similar to vi, it also allows the user to read and write files
* `systemctl start dhcpd`: Starts the DHCP service - You have to restart after changing a service config file (Linux)
* `systemctl status dhcpd`: Checks the status of the DHCP service
* `systemctl restart dhcpd`: Restarts the DHCP service
* `systemctl enable dhcpd`: Enables the service to start at boot - Forgetting this will cause the service to fail on reboot
* `firewall-cmd --list-all`: Shows the default firewall that allows DHCPv6 clients and ssh
* `firewall-cmd --add-service=dhcp --permanent`: Permanently adds the following ports configured. Failing to do this will cause any changes to be lost on reboot
* `firewall-cmd --reload`: Reloads the firewall
* `sudo cat /var/log/messages | grep wks01-[name]`: Raises privileges in order to view the associated DHCP logs that contain the name of the workstation and outputs them onto the console. If this doesn't work or the file is missing, below is the command to show the log files
* `journalctl | grep wks01-[name]`: Works the same as the above command; outputs the contents of the DHCP log onto the console. Should be used if the above command does not work
* `grep [input]`: Searches for the [input] item in a file or directory that matches the name, `egrep` does the same but without being regex sensitive
* `sudo nano /etc/dhcp/dhcpd.conf`: Allows the user to edit the DHCPD config file to add or remove lines of code
* `default-lease-time [integer]`: Sets the default lease time for a DHCP client, used in the dhcpd.conf file
* `max-lease-time [integer`: Sets the maximum length of time for a DHCP client, used in the dhcpd.conf file
* `sudo -i`: Elevates user to root
* `clear`: Clears screen
* `useradd`: Adds a new user
* `passwd`: Adds a password for the new user
* `ls [directory]`: Shows the contents of a directory, usually other directories nested in them
* `ls -ld [directory]`: More specified, shows permissions for that directory and what group they are in
* `ls -l [directory]`: More specified, shows permissions for directories and files and what group those items are in
* `groupadd`: Adds a group
* `usermod --aG [group name] [user name]`: Adds a user to a specified group
* `mkdir`: Creates a directory
* `rm`: Removes a directory or file
* `su - [user]`: Access a user's account
* `pwd`: View the directory you are in
* `echo [input] > [file name]`: Redirects input into a new or specified file
* `cat`: Displays content of a file or directory
* `exist`: Exits out of an account or the console itself
* `chgrp [group name] [directory or file within]`: Changes the group for the specified directory or file within that directory
* `chmod [g,u,o](+/-)[r,w,e]`: Edits permissions for either a group, user or other. `+` adds permissions while `-` removes them.
* `echo [input] >> [file name]`: Appends input to the file rather than replacing it
* `chmod [type][add/remove][rwe] *`: Applies permissions to all applicable files or directories nested within a directory. Only clears the flags for what that user or group has access to
* `cd [directory]`: Changes user to be in the specified directory
* `chown [user] [directory or file]`: Changes the owner of a directory or file

## Tips & Tricks
Adding permissions follows owner-group-other in 4 bits.
Each permission (read, write, execute) is in octal notation, with 100 being read, 010 being write, and execute being 001.

`r`: 100 (4)

`w`: 010 (2)

`e`: 001 (1)


The numbers, when added, can also list what permissions can be given to any of the options. As an example, running `chmod 700` gives the owner of that item access to read, write and execute, but prevents users in the same group and from others groups from accessing it. Can also be expressed as `chmod u+rwx,g-rwx,o-rwx`.
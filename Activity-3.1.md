# Activity 3.1
## Lab Description:
In this lab, we used nmap and nslookup to perform DNS enumeration on a network.

## Useful Commands:

* `sudo nmap -Pn --open -p [PORT] [IP ADDRESS]/[SUBNET MASK] -oG [FILENAME]`: Performs a no-ping DNS query on the specified port against a network, searching for open ports before exporting everything into a file as a greppable output.
* `cat [FILENAME] | grep -v "^$" | grep "Host" | grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" | sort | uniq`: Sorts through the text output from the previous command to show each unique IP address in the file.
* `sudo nmap -sL [IP ADDRESS]/[SUBNET MASK] | grep "(" | awk '{print $5, $6}`: Runs an nmap scan against a network and prints out the system name and IP of the device in the DNS network.
* `cat [FILENAME] | grep -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" | awk {'print $1, $5'} | grep -v ";"`: Parses contents within the file inputted that shows the hostname and IP address.

## Issues Encountered:
During this lab, I had to redo installing Github onto Ubuntu as I had forgotten the passphrase required to push/pull from the dedicated repo I made for the course. I also had come across some issues regarding DNS as instead of 10.0.5.22 being shown, the DNS server was 10.0.5.20. As well for deliverable 6, I wasn't fully able to get the hostnames of each of the devices within the DNS server when running nmap in my terminal as none of the scans would produce a hostname.
# Lab 5.1
## Lab Description:
Wazuh WAF

## Useful Commands:

**Rocky:**
* `sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`: Installs mod_security on Rocky OS for use along with various php dependencies for it.

**Tips:**
- Create a firewall rule labeled 999 that has its action set to accept and its source address to the webserver on DMZ-to-WAN to allow for installations from the internet. Make sure to delete it afterwards!

**PHP Shells I used:**
- [artyuum's Github - Simple PHP Web Shell](https://github.com/artyuum/simple-php-web-shell/blob/master/index.php)
- [heiswayi's Github - Simple PHP Shell](https://github.com/heiswayi/simple-php-shell/blob/master/shell.php)

## Issues Encountered:

Many.

I encountered many issues regarding the firewall setup for both the fw01 and fw-mgmt VMs. These mainly included connectivity problems between the different networks not being able to communicate with each other. These were resolved by adjusting the rules either to accept connections from certain outside machines or adjusting the range of IP addresses needed. Troublshooting and determining where the problem in was vital as well, isolating where a problem is using connectivity checks and looking through logs to see where the firewall is dropping the connection packets.

## Vyos Firewall Configurations:

**FW01**: [Configs](https://github.com/K-Trujillo/Cyber-Tech-Journal/blob/main/fw_configs/fw01-config.txt)

**FW-MGMT**: [Configs](https://github.com/K-Trujillo/Cyber-Tech-Journal/blob/main/fw_configs/fw-mgmt-config.txt)
# Lab 5.1
## Lab Description:
Wazuh WAF

## Useful Commands:

**Rocky:**
* `sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`: Installs mod_security on Rocky OS for use along with various php dependencies for it.
* `sudo chown -R [USERNAME]:[USERNAME] [PATH/TO/FILE]`: Changes ownership of a file
* `ls -lZ [PATH/TO/FILE]`: Checks the file or folder for its current SELinux context
* `sudo chcon -t httpd_sys_rw_content_t /var/www/html/[FILE NAME] -R`: Sets the SELinux content of the file or folder to httpd_sys_rw_content_t
* `sudo setsebool -P httpd_can_sendmail on`: Makes the changes above persistent
* `/sbin/ip addr`: Shows the ip address of a machine, use this if ifconfig is not installed

**Tips:**
- Create a firewall rule labeled 999 that has its action set to accept and its source address to the webserver on DMZ-to-WAN to allow for installations from the internet. Make sure to delete it afterwards!
- If you can't access a php file in a browser, check the SELinux permissions!

**PHP Shells I used:**
- [artyuum's Github - Simple PHP Web Shell](https://github.com/artyuum/simple-php-web-shell/blob/master/index.php)
- [heiswayi's Github - Simple PHP Shell](https://github.com/heiswayi/simple-php-shell/blob/master/shell.php)

## Issues Encountered:

I came across an issue regarding file permissions when it came to trying to access php files from RW01. I had to change the permissions of the files, as well as to allow them through SELinux so that they can accessed. After adding them, I was able to open them in a web browser as intended.
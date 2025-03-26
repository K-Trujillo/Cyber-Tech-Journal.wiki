# Lab 07
## Lab Description:
In this lab, we set up a web server using Apache and joined it to the local domain.

## Useful Commands:

* `sudo yum install httpd -y`: Installs HTTP services.
* `sudo systemctl start httpd`: Starts HTTP services.
* `sudo systemctl enable httpd`: Enables HTTP services.
* `sudo firewall-cmd --permanent --add-service=http`: Permanently allows HTTP services through the firewall.
* `sudo firewall-cmd --permanent --add-service=https`: Permanently allows HTTPS services through the firewall.
* `sudo firewall-cmd --zone=public --add-port=[port number/protocol] --permanent`: This command permanently adds a port and protocol to the firewall to allow packets from those specific protocols through the firewall.
* `sudo firewall-cmd --reload`: Reloads the firewall to apply changes.
* `sudo systemctl status httpd`: Shows the status to see whether HTTPD is running or not.
* `sudo rm /etc/httpd/conf.d/welcome.conf/`: Removes the existing directory for `welcome.conf/`.
* `sudo touch index.html`: Gives the user access to edit the html file.
* `sudo nano index.html`: Allows direct access to edit the contents of the file.
* `sudo yum install -y php`: Installs php services.
* `sudo touch index.php`: Gives the user access to edit the php file.
* `sudo nano index.php`: Allows direct access to edit the contents of the file; this will allow the user to use scripting to add elements to an HTML file such as incrementation of elements. Example as follows:

`<?php`
`echo "HELLOW SYS255</br>";`
`for($x=1; $x <= 10; $x++)`
`{`
`echo "X is now: $x</br>";`
`}`
`?>`

* `sudo yum install -y realmd sssd oddjob oddjob-mkhomedir samba-common samba-common-tools krb5-workstation`: Installs RHEL to consolidate Linux accounts to Windows ADDS.
* `realm join --user=[your domain admin username]@[YOUR DOMAIN.LOCAL] [your domain.local]`: Adds the account and machine to the local domain of your choosing. Make sure that when entering the domain admin account, the local domain is spelt in all caps, (EX: admin@ADMIN.LOCAL).
* `realm list`: Lists information about the machine including their realm and domain name.


## Issues Encountered:
There were no major issues encountered during this lab. The only issue faced was during the attempt to join the Linux workstation to the Windows Domain. I was getting an error regarding the hostname of the device and that it couldn't connect to the domain because of it. It had turned out that I forgot to setup the hostname for the web server, and once I gave the web server the correct name I was able to join it to the Windows domain.

## Apache Installation & Firewall-cmd Configs
To set up your web server, on Linux you must install Apache services as well as to allow TCP ports through your firewall. This is done through the Linux kernel either from command line from the device itself or through SSH using PowerShell or PuTTY. This assumes that you have properly configured the basic settings for the device. Below are the following commands that you must run in order to install and configure these applications.

* `sudo yum install httpd -y`: Installs HTTP services, `sudo systemctl start httpd` will start the services, and running `sudo systemctl enable httpd` will enable httpd for your device.
* `sudo firewall-cmd --permanent --add-service=http`: Permanently allows HTTP services through the firewall.
* `sudo firewall-cmd --permanent --add-service=https`: Permanently allows HTTPS services through the firewall.
* `sudo firewall-cmd --zone=public --add-port=[port number/protocol] --permanent`: This command permanently adds a port and protocol to the firewall to allow packets from those specific protocols through the firewall.
* **NOTE: The above commands do the same thing, if the first two commands do not work on your system, run the third command with 80/tcp and 443/tcp to allow the protocol through the firewall.**
* `sudo firewall-cmd --reload`: Reloads the firewall to apply changes.
* `sudo systemctl status httpd`: Shows the status to see whether HTTPD is running or not.

## Linux Domain Join
To join your Linux web server to a Windows Domain, you must install RHEL to consolidate between the device running Linux and the domain using Windows. After installing RHEL, you will be able to join the Linux device. Below are the following commands in order that you need to run in order to join your device to the domain. Make sure your device is properly configured and has a hostname, otherwise you will be unable to join to the domain.

* `sudo yum install -y realmd sssd oddjob oddjob-mkhomedir samba-common samba-common-tools krb5-workstation`: Installs RHEL to consolidate Linux accounts to Windows ADDS.
* `realm join --user=[your domain admin username]@[YOUR DOMAIN.LOCAL] [your domain.local]`: Adds the account and machine to the local domain of your choosing. Make sure that when entering the domain admin account, the local domain is spelt in all caps, (EX: admin@ADMIN.LOCAL).
* `realm list`: Lists information about the machine including their realm and domain name.

Afterwards, your device should be added to the domain; double check using your AD to ensure that the device was properly connected and shows up in the computers directory.
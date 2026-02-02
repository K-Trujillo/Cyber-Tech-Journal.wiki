# Lab 02
## Lab Description:
Timezones & Logging

## Useful Commands:

**Ubuntu:**
* `date`: Shows the date for the system
* `logger -t test [MESSAGE]`: Creates a test logger that produces the message for logging (also works for Redhat systems)
* `sudo cat /var/log/syslog`: Shows logs for Ubuntu linux
* `sudo nano /etc/rsyslog.conf`: Allows the user to edit the rsyslog config
   * Disable/comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat` for increased fidelity & timezone info!
* `ssh [USER]@[IP ADDRESS]`: Allows the user to ssh into another device as a user for that device

**Rocky:**
* `sudo cat /var/log/messages`: Shows logs for Rocky linux
* `ssh [USER]@[IP ADDRESS]`: Allows the user to ssh into another device as a user for that device
* `hostname`: Shows the system hostname
* `sudo dnf install wget`: Installs wget
* `sudo dnf install tree -y`: Installs tree
* `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`: Installs the custom sec350 rsyslog config. SAVE THIS TO /etc/rsyslog.d OR YOU'LL BE SMOKED IN A DRIVE-BY ELDRITCH BLAST SHOOTING!!!
* `sudo systemctl restart rsyslog`: Restarts rsyslog
* `ls -lR --color /var/log/remote-syslog/`: shows all of the folders and files in the remote-syslog dir. MAKE SURE YOU RUN A LOGGER ON ANOTHER SYSTEM OR ELSE THERE WILL BE NOTHING THERE AND YOU WILL TROUBLESHOOT FOR 15 MINUTES TO FIGURE OUT WHY IT DOESN'T EXIST!!!

**VyOS:**
* `set system syslog remote [IP ADDRESS] facility authpriv level info`: Adjusts the VyOS config to send auth messages to the IP address of the syslog device

**RSyslog**

Server:
* `sudo vi /etc/rsyslog.conf`:
   * Comment out `Provides UDP syslog reception` modules & input
   * Comment out `Provides TCP syslog reception` modules & input
   * Do these if you want to make your own custom rsyslog drop-in file!

Client:
* `/etc/rsyslog.d/[FILE NAME].conf > authpriv.* @[IP ADDRESS]`: Forwards all authentication events to the IP address of the syslog server

## Tips
**How to Install Google Remote Desktop:**
* Link:[Here](https://champlain.instructure.com/courses/2616664/assignments/40127546?module_item_id=122443151)

## Issues Encountered:
Ethernet disconnected when testing IP address, had to switch to wired connection to add in the IP address, netmask, gateway and DNS manually.
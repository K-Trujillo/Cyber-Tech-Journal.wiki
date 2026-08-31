# Class Lab 1-0
## Lab Description:
In this lab, we reset the password for a Cisco 3750 switch and a Cisco 1841 router.

## Process:
3750
- Plug to electricity
- Connection to console from the switch port to the PC
- Serial cable + computer
- Enable telnet for Windows 11: 
   > https://manage.accuwebhosting.com/knowledgebase/4720/How-to-enable-telnet-in-Windows-10-or-Windows-11.html
- Or install puTTy.exe
- After enabling telnet + installing puTTy, get into the switch
- Double check serial line to be the same - check comm line
- Commands
   > https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html
   - Mode
   - Chgport - this checks the serial port what it is
   - flash_init
   - load_helper
   - dir flash:
   - rename flash:config.text flash:config.old
   - boot
   - n
   - en
   - copy flash:config.text system:running-config
   - configure terminal
   - enable secret <new_secret_password>
   - enable password <new_enable_password>
   - line vty 0 15
   - password <new_vty_password>
   - login
   - line con 0
   - password <new_console_password>
   - write memory

1841
- Plug into electricity
- Connect cable to monitor & flip router on
- puTTY into the router, turn router off and on
- Boot w/ ctrl + break to access ROMMON
- Commands
   > https://community.cisco.com/t5/switching/how-to-reset-cisco-router-1841-password/td-p/2065749
   - confreg 0x2142
   - reset
   - 'no' to init setup
   - enable
   - copy startup-config running-config
   - configure terminal
   - enable secret <password>
   - config-register 0x2102
   - write memory

## Issues Encountered:
For the switch, we encountered an issue where it did not have a password in the first place. We only found this out after we were attempting to reset the password, only to be met with the switch not recognizing some of the commands used. For the router, we had better results and were able to reset the password properly. The only issue we encountered was not having admin privileges on one of the computers to install puTTY and Telnet but those were easily fixed.

Before resetting these devices, ensure that they have had passwords in the first place. If the device is an older model, the documentation for them may no longer be available. In those cases, the steps will most likely be found in forum posts such as Cisco's community forums.

***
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
- 

## Issues Encountered:

***
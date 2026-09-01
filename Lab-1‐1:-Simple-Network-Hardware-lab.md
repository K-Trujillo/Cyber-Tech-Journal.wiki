# Class Lab 1-1
## Lab Description:
In this lab, we used hardware to create a simple network consisting of two end devices, two switches and a router.

## Process:
Setting Up The Switch:
- Plug switch in
- Connect workstation to the switch via ethernet cable

Setting Up The Workstation:
- Connect workstation to the switch via ethernet cable
- Plug in USB containing Kali boot
- Restart workstation & press ESC to select the Kali boot
- Login as Kali user
- Edit IP settings to change IP address

Setting Up The Router:
- Log in to router using password (it's a very naughty password, hint hint)
- Set up routing for both subnets
- Save config

## Useful Commands:
Kali Linux
- ``sudo nano /etc/network/interfaces``: Allows you to edit the IP for a Kali Linux distro
- ``sudo systemctl restart networking``: Restarts the network for changes to apply
- ``sudo rm /etc/resolv.conf``: Removes the existing resolv config to be remade
- ``sudo nano /etc/resolv.conf``: Creates a new resolv config file

Cisco 1841 Router
- ``enable``
- ``configure terminal``
- ``interface [INTERFACE NAME eg: FastEthernet0/0]``
- ``ip address [IP ADDR FOR NETWORK eg: 192.168.1.1] [SUBNET MASK IP]``
- ``not shutdown``
- ``exit``
- ``end``
- ``write memory``
- ``copy running-config startup-config``
- ``show interfaces``

## Issues Encountered:

I encountered an issue towards the end of the lab disconnecting the workstation from Kali. I had unplugged the USB stick during the restart process which got the workstation stuck on the reboot screen. After disconnecting the workstation and turning it off for a few seconds, plugging it back in and starting the workstation fixed the issue and I was able to revert back to Windows 11 normally.

***
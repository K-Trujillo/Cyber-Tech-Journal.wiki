# Activity 4.1
## Lab Description:
In this lab, we used passive recon to gather information to gain access to the VM Cupcakke, escalating privileges to retrieve text flags.

## Useful Commands:

* `grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"`: Get's the IP address of an extracted string. Use this in pipes.
* `nmap -n -vv -sn [IP]`: Conducts an nmap search that ignores ports and DNS scanning, while being verbose.
* `fping -r1 [IP]`: Conducts an fping that only retries pinging an IP once.

## Issues Encountered:
During off hours, I tried running my ping and fping scripts but they didn't work and I thought I had done something wrong with them. However, during class, my scripts began to run as intended as there were enough up hosts for the scripts to ping. As well, with fping, after greping for the up hosts I tried to remove the ICMP output when it printed to the CLI as I didn't want it those ICMP messages to be added to the IP text file. However, it turns out that those ICMP messages only appear in the terminal and did not output to the IP file.
# Securing SSH
## Assignment Description:
In this lab, we used the DHCP configurations from the last lab to have wks01 use DHCP IP settings instead of manually setting the IP.

## Useful Commands:

* `nano /etc/ssh/sshd_config`: Allows the user to edit the files pertaining to remote SSH access
* `journalctl -u ssh`: Displays the SSH logs
* `journalctl -u -sshd`: Displays the SSHD logs, can be used if the prior command does not work
* `cat /etc/passwd`: Shows the uid, guid and more information about all users on a system
* `id [user]`: Shows the uid, guid and groups of a specified user

## How To Secure SSH:
To secure SSH logins and prevent root logins from SSH, using admin access you must edit the `sshd_config` file located in the `/etc/ssh/` directory. Using either `nano` or `vi` to edit the file, the two variables that need to be edited are the `PermitRootLogin [yes/no]` and `LogLevel [INFO]` for logging SSH attempts. By setting `PermitRootLogin` to `no`, this will prevent root logins from any remote SSH programs such as PuTTY.

## Issues Encountered:
The only issue encountered was being unable to view the logs using `journalctl -u ssh`, however this was remedied using `journalctl -u -sshd`.
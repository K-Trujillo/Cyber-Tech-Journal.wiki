# Linux File Permissions
## Assignment Description:
In this assignment, we set up users, groups and permissions through the Linux UI console.

## Useful Commands:

* `sudo -i`: Elevates user to root
* `clear`: Clears screen
* `useradd`: Adds a new user
* `passwd`: Adds a password for the new user
* `ls [directory]`: Shows the contents of a directory, usually other directories nested in them
* `ls -ld [directory]`: More specified, shows permissions for that directory and what group they are in
* `ls -l [directory]`: More specified, shows permissions for directories and files and what group those items are in
* `groupadd`: Adds a group
* `usermod --aG [group name] [user name]`: Adds a user to a specified group
* `mkdir`: Creates a directory
* `rm`: Removes a directory or file
* `su - [user]`: Access a user's account
* `pwd`: View the directory you are in
* `echo [input] > [file name]`: Redirects input into a new or specified file
* `cat`: Displays content of a file or directory
* `exist`: Exits out of an account or the console itself
* `chgrp [group name] [directory or file within]`: Changes the group for the specified directory or file within that directory
* `chmod [g,u,o](+/-)[r,w,e]`: Edits permissions for either a group, user or other. `+` adds permissions while `-` removes them.
* `echo [input] >> [file name]`: Appends input to the file rather than replacing it
* `chmod [type][add/remove][rwe] *`: Applies permissions to all applicable files or directories nested within a directory. Only clears the flags for what that user or group has access to
* `cd [directory]`: Changes user to be in the specified directory
* `chown [user] [directory or file]`: Changes the owner of a directory or file

## Useful Tips:
Adding permissions follows owner-group-other in 4 bits.
Each permission (read, write, execute) is in octal notation, with 100 being read, 010 being write, and execute being 001.

`r`: 100 (4)

`w`: 010 (2)

`e`: 001 (1)


The numbers, when added, can also list what permissions can be given to any of the options. As an example, running `chmod 700` gives the owner of that item access to read, write and execute, but prevents users in the same group and from others groups from accessing it. Can also be expressed as `chmod u+rwx,g-rwx,o-rwx`.


## Issues Encountered:
No issues were encountered during the setup of the assignment.
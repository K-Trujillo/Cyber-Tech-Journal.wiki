# Activity 5.1
## Lab Description:
In this lab, we used CEWL, rsmangler and hydra to guess the passwords of several users on the bios machine.

## Useful Commands:

* `cewl -d 5 -m 4 -w [TEXTFILE] [IP ADDRESS]`: Creates a list of words from the given IP address and page, outputs it to a file with a depth of 2 and a minimum word length of 4.
* `rsmangler -f [INPUT FILE TO MANGLE] -m [MINIMUM LENGTH OF STRING] -x [MAXIMUM LENGTH OF STRING] -o [OUTPUT FILE]`: Mangles content within a file with a minimum and maximum length of the mangled output. This is then outputed to a named file.
* `hydra -l [USERNAME] -P [FILE] -t 4 -K ssh`: Uses Hydra to look for a valid password for the username with the number of tasks being 4 and does not repeat failed attempts. This is done through ssh.
* `hydra -l [USERNAME] -P [PASSWD FILE] http-post://[IP ADDR]:[PORT]/[PAGE]`: A Hydra session directly into an http page
* `rsmangler --file [FILE INPUT] -m [MINIMUM] -x [MAXIMUM] > [OUTPUT FILE]`: Another method of exporting mangled passwds to a file

## Tips:
* Set up a `.gitignore` file to put in files that you don't want uploaded to Github, especially larger files that might not be pushed correctly to the repo.
* When defining a server, don't append `-` to it, just leave it as is.
* Hydra HTTP and Hydra SSH take different amounts of time to crack; prepare ahead!

## Reflection

## Issues Encountered:
An issue I encountered during the lab was assembling my hydrassh.sh script so that I can easily repeat hydra attempts. I kept appending `-` to my services, which would break my script. Removing the `-` ended up fixing my script. I also had an issue trying to determine what service to use to get into 10.0.5.21/admin. Originally, I thought I had to use HTTP specifically instead of ssh in order to get the name and passwords. However, I could still use ssh to get the user and password information. I encountered another issues in regards to getting rsmangler to generate a new password, I thought it was not creating new mangled files when it actually was. As well with the help of my professor, I was able to figure out how to get hydra http to work properly.

## Captured Users:
Format: username-passwd
IP: 10.0.5.21

### HTTP
* Pippin: pippin-adminPippin
* Samwise: samwise-RosieRosie
* Frodo: frodo-1Brandywine
* Bilbo: bilbo-Rivendell107

### SSH
* Pippin: peregrin.took-28Peregrin
* Samwise: samwise.gamgee-
* Frodo: frodo.baggins-
* Bilbo: bilbo.baggins-
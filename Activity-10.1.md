# Activity 10.1
## Lab Description:
In this activity, we explored different Linux permission vulnerabilities.

## Useful Commands:

* `stat /PATH/TO/FILE`: Checks the information for the specific file
- `sudo chmod u+s [FILE NAME]`: Changes the permissions for the file
- `find / -perm -u=s -type f 2>/dev/null`: Locates files that have the u+s permission type
- `find /etc -type f -perm -o+w 2>/dev/null`: Locates files with world writable permissions

## Tips:

## Reflection
none

## Captured Users:
[Crack Passwords](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Cracked-Passwords)
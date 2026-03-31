# Activity 7.1
## Lab Description:
In this lab, we exploited Pippin using ftp, webshells and hash cat.

## Useful Commands:

* `hashcat -m 12100 -a 0 -o [OUTPUT FILE] [UNSHADOWED FILE] [WORDLIST FILE]`: Uses hashcat to crack a PBKDF2-HMAC-SHA512 hash. Note: you will have to remove the ``:pbkdf2:`` in the beginning and the ``64`` from the hash. Otherwise hashcat will not recognize it as a hash file.

## Tips:
* PBKDF2-HMAC-SHA512 hashes are handled a little differently. You have to remove certain parts in order for hashcat to recognize it as a hash.
* PHP webshells might not always show their output in the browser, you'll have to get them from the terminal itself.
* Logging into FTP can result in an anonymous user, you can put in anonymous@[IP ADDRESS] to enter into a system.
* You can upload local files uses FTP.
* MySQL is navigated differently; you need to add ``;`` at the end of every command.

## Reflection


## Captured Users:
[Crack Passwords](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Cracked-Passwords)
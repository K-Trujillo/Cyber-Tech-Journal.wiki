# Activity 7.1
## Lab Description:
In this lab, we exploited Pippin using ftp, webshells and hash cat.

## Useful Commands:

* `hashcat -m 12100 -a 0 -o [OUTPUT FILE] [UNSHADOWED FILE] [WORDLIST FILE]`: Uses hashcat to crack a PBKDF2-HMAC-SHA512 hash. Note: you will have to remove the `:pbkdf2:` in the beginning and the `64` from the hash. Otherwise hashcat will not recognize it as a hash file.
* `ftp [USERNAME*]:[IP ADDRESS]`: Logs into an FTP server. Note: username is only inputted if the FTP server is not anonymous. You cannot elevate to root if anonymous.
* `mysql -u [USERNAME] -p [PASSWORD]`: Logs into a MySQL database.
* `put [FILE NAME]`: Uploads a file to the FTP server.

## Tips:
* PBKDF2-HMAC-SHA512 hashes are handled a little differently. You have to remove certain parts in order for hashcat to recognize it as a hash.
* PHP webshells might not always show their output in the browser, you'll have to get them from the terminal itself.
* Logging into FTP can result in an anonymous user, you can put in `anonymous@[IP ADDRESS]` to enter into a system.
* You can upload local files uses FTP.
* MySQL is navigated differently; you need to add `;` at the end of every command.
* In the `mediafire` database in an MySQL server, there is a table called `users`. In there contains valuable user information, including encrypted hashes.
* Always double check the formatting of the hash; certain hashes require different methods of formatting in order to be recognized by hashcat or JtR.
* `LocalSettings.php`, if not configured correctly, could show sensitive information in plain text.

## Reflection
This lab I learned about how to log into an FTP server through command line, which I have not done before. I have used an FTP server years ago for uploading files to a private server, but I never considered how insecure they can be. Even when having the server as anonymous, there are still cracks that can be exploited. I also learned about different hash styles and their requirements to be read by hashcat or JtR. Webshells uploaded to a web server can also prove fruitful in obtaining sensitive information, as well as SQL services too. MediaWiki, which uses FTP, php and SQL, has a database titled `mediawiki`. Going into that database, there is a table called `users` which contains valuable information including user hashes.

One of the most obvious mistakes is allowing anyone to upload a file to an FTP server. These files can contain malicious scripts which can be exploited to find information such as usernames and `/etc/passwd` files. The second mistake I noticed is not using environmental variables in the `LocalSettings.php` file. Storing usernames and passwords in plain text is dangerous as anyone can go into that file and see that information. Lastly, hiding certain tables like `user` in `mediawiki` can prevent attackers from getting into information about users. Almost any hash can be cracked, even if a username is not provided or it uses a different hashing algorithm to encrypt the information.

## Captured Users:
[Crack Passwords](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Cracked-Passwords)
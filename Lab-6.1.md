# Activity 6.1
## Lab Description:
In this lab, we cracked passwords using John The Ripper & Hashcat.

## Useful Commands:

* `unshadow [PASSWORD FILE] [SHADOW FILE] >> [UNSHADOW FILE].txt`: Creates an unshadowed file using contents from /etc/passwd and /etc/shadow.
* `john [UNSHADOWED FILE] --format=[ENCYPTION FORMAT] --wordlist=[WORDLIST FILE]`: Uses the unshadowed file along with an encryption algorithm and a wordlist file to crack a potential password using John the Ripper
   - Ex: `--format=sha512crypt`
* `hashcat -m [ENCRYPTION ID] -a 0 -o [OUTPUT FILE] [UNSHADOWED FILE] [WORDLIST FILE]`: Uses hashcat to crack a hash, passing in the encryption algorithm, output file, shadow file, and a wordlist to run against. The wordlist cannot be short, otherwise hashcat will not be able to run against it.
   - Ex: `-m 1800` for SHA-512

## Tips:
* John the Ripper creates very.. amusing.. session names (what even is an erotic albert??)
* To get a password hash, you need to get the shadowed hash from the `/etc/shadow/ file. Using a tool like unshadow, you can provide the `/etc/passwd` and the `/etc/shadow` to create a unshadowed file with a usable hash to crack.
* Hashes will often have an indicator of that hash they are at the beginning of the hash. The format of a hash is this: `$[HASH TYPE]$[ROUNDS]$[SALT]$[HASH OR SALTED HASH]`. The `$` sign indicates a different section of the hash.
* Cracking with John the Ripper requires passing in the unshadowed hash file, the type of encryption it uses, and the wordlist to run against it (see above commands for an example).
* Cracking with hashcat requires passing the encryption used by the hash file, an output file, the unshadowed file, and a wordlist to run against. Hashcat uses ids for encryption types, so you have to type in `hashcat -h | grep [HASH ID OR HASH NAME]` to get the exact id of the encryption algorithm you need (see above commands for an example).
* Typically, the first part of the shadowed/unshadowed hash file will have the encryption type. SHA-256 and SHA-512 use numeric values of `$5$` and `$6$` respectively. The algorithm used for SHA encryption is called shacrypt and is used by most modern Unix systems (see this link for an example of shacrypt: [oleksiyk 
/ shacrypt](https://github.com/oleksiyk/shacrypt)

## Reflection
This lab was personally easier compared to the ones before as I really enjoyed looking for the type of encryption used by the `/etc/shadow` files. I ended up spending time researching into what was the type of hash used and using simple tools on my own to try to figure it out before using JtR or hashcat. I mostly found information regarding SHA-265, but I noticed that SHA-265 uses `$5$` as its indicator, and since SHA-512 comes after SHA-265, I deduced on my own that it uses `$6$` as that made the most sense. The few challenges I had during this lab was the amount of time I spent trying to crack the unshadowed files with JtR, and trying to debug using Python in shell.

## Issues Encountered:
Trying to figure out how to do python in bash shell, I kept getting a format error which was from me trying to do everything in one line. I needed a `;` at the end of `sha512-crypt` in order to actually do the `print()` function.

## Captured Users:
[Crack Passwords](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Cracked-Passwords)
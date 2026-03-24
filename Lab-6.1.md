# Activity 6.1
## Lab Description:
In this lab, we cracked passwords using John The Ripper & Hashcat.

## Useful Commands:

* `unshadow [PASSWORD FILE] [SHADOW FILE] >> [UNSHADOW FILE].txt`: Creates an unshadowed file using contents from /etc/passwd and /etc/shadow.
* `john [UNSHADOWED FILE] --format=[ENCYPTION FORMAT] --wordlist=[WORDLIST FILE]`: Uses the unshadowed file along with an encryption algorithm and a wordlist file to crack a potential password using John the Ripper
   - Ex: `--format=sha512crypt`

## Tips:
* John the Ripper creates very.. amusing.. session names (what even is an erotic albert??)

## Reflection

## Issues Encountered:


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
* Gandalf: gandalf.grey-
* Boromir: boromir-
* Galadriel: galadriel-
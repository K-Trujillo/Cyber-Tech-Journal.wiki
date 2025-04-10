# Linux Assessment

What To Do:

* Configure Blog01
   * Add to LAN
   * Add new user to blog01
      * ``useradd kristel``
      * ``passwd [password here]``
      * ``usermod -- aG wheel kristel``
   * Change blog01 name ``blog01-kristel``
   * Change IP settings:
      * IP: 10.0.5.22
      * Gateway: 10.0.5.2
      * DNS: 10.0.5.6
      * Search domains: ``kristel.local``
      * Set system hostname: ``blog01-kristel``
* Set up Apache server and add to domain
   * [See Lab07](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Lab-07)
* Set up WordPress in Linux Rocky OS
   * [See Linux Installation Here](https://ciq.com/blog/how-to-install-wordpress-on-rocky-linux/)
   * [Or Here](https://www.linuxhelp.com/how-to-install-wordpress-cms-on-rocky-linux-9-2)
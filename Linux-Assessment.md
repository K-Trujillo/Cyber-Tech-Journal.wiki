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
   * [CQI Blog](https://ciq.com/blog/how-to-install-wordpress-on-rocky-linux/)
   * [Linux Help](https://www.linuxhelp.com/how-to-install-wordpress-cms-on-rocky-linux-9-2)
   * [Cloud Spinx](https://cloudspinx.com/install-wordpress-with-nginx-on-rocky-linux-almalinux/)
   * [WordPress Docs](https://docs.rockylinux.org/guides/cms/wordpress-on-lamp/)
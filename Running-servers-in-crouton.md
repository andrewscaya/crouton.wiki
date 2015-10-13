If you plan to run a server within crouton, you'll need the following:

1. Install the iptables package, `sudo apt-get install iptables`
2. Add a line to `/etc/rc.local` to launch the service you want. Examples for different services are given below.
3. Add a line to `/etc/rc.local` to open the firewall, for example:
    1. `/sbin/iptables -P INPUT ACCEPT` to accept all inbound traffic. Or,
    2. `/sbin/iptables -I INPUT -p tcp --dport 22 -j ACCEPT` to accept a specific port, e.g. `22` for the SSH example.

This will start the server when the chroot is started, not when ChromeOS is booting. To auto-start the chroot on ChromeOS boot, see [[these instructions|Autostart crouton chroot at ChromeOS startup]].

# OpenSSH Server
Add the following to /etc/rc.local to enable ssh into your chroot. Tested in Ubuntu 13.10. Previously /etc/init.d/ssh start was all that was needed. Works well with [Secure Shell](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo) Chrome app.

On Jessie and Sid only the iptables rule is needed. `sudo system ssh start` will work to start the server.

```
mkdir -p -m0755 /var/run/sshd
/usr/sbin/sshd
```
# LAMP
You'll need to start Apache and MySQL on your rc.local

1. nano /etc/rc.local
2. Paste this using shift+ctrl+v, save with ctrl+x
```
/etc/init.d/apache2 start

export HOME=/etc/mysql
umask 007
[ -d /var/run/mysqld ] || install -m 755 -o mysql -g root -d /var/run/mysqld
/usr/sbin/mysqld &
```
3. save with ctrl+x
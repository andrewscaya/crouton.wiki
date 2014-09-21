If you plan to run a server within crouton, you'll need the following:

1. Install the iptables package, `sudo apt-get install iptables`
2. Add a line to `/etc/rc.local` to launch the service you want. Examples for different services are given below.
3. Add a line to `/etc/rc.local` to open the firewall, for example:
    1. `/sbin/iptables -P INPUT ACCEPT` to accept all inbound traffic. Or,
    2. `/sbin/iptables -I INPUT -p tcp --dport 22 -j ACCEPT` to accept a specific port, e.g. `22` for the SSH example.

This will start the server when the chroot is started, not when ChromeOS is booting. To auto-start the chroot on ChromeOS boot, you need to:

1. allow changes to the rootfs (see https://gist.github.com/DennisLfromGA/6690677); but careful:
> I've read that this supposedly 'breaks' updates but I've been doing this literally for years and I still get each and every update.

2. add to the rootfs an initscript that starts the chroot (see https://gist.github.com/DennisLfromGA/6443733 and comments).

# OpenSSH Server
Add the following to /etc/rc.local to enable ssh into your chroot. Tested in Ubuntu 13.10. Previously /etc/init.d/ssh start was all that was needed. Works well with [Secure Shell](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo) Chrome app.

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
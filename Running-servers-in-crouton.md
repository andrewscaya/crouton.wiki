If you plan to run a server within crouton, you'll need the following:

1. install the iptables package (`sudo apt-get install iptables`) ;
2. add a line to /etc/rc.local to launch the service you want (for example: `/etc/init.d/ssh start`) ;
3. add a line to /etc/rc.local to open the firewall: `/sbin/iptables -P INPUT ACCEPT`

# OpenSSH Server
Add the following to /etc/rc.local to enable ssh into your chroot. Tested in Ubuntu 13.10. Previously /etc/init.d/ssh start was all that was needed. Works well with [Secure Shell](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo) Chrome app.

```
mkdir -p -m0755 /var/run/sshd
/usr/sbin/sshd -D &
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

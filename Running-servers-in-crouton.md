If you plan to run a server within crouton, you'll need the following:

1. install the iptables package (`sudo apt-get install iptables`) ;
2. add a line to /etc/rc.local to launch the service you want (for example: `/etc/init.d/ssh start`) ;
3. add a line to /etc/rc.local to open the firewall: `/sbin/iptables -P INPUT ACCEPT`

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

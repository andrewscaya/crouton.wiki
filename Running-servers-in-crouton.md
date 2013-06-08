If you plan to run a server within crouton, you'll need the following:

1. install the iptables package (`sudo apt-get install iptables`) ;
2. add a line to /etc/rc.local to launch the service you want (for example: `/etc/init.d/ssh start`) ;
3. add a line to /etc/rc.local to open the firewall: `/sbin/iptables -P INPUT ACCEPT`
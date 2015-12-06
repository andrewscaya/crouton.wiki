## Browsing smb shares in a chroot

**Note:** This should work on a standard chroot with no additional smb packages installed.  
Mounting smb shares in a chroot is easy. It can be done with browsing with for example filemanager "pcmanfm". On LXDE this is the default filemanager on xfce we have thunar.
Thunar gave me an error: `Failed to open "/ on ".` Still have to do research on what the problem is.
Unity/gnome/kde needs to be tested.  
 
Therefor on xfce we also install pcmanfm with:
```
$ sudo apt-get install pcmanfm
```
Then one problem still exists when you want to browse to your network drives you will have to open some ports of the chromeos firewall. See http://terokarvinen.com/linux/doc/samba-quickstart.html bottom of the page.
So open a crosh shell ctrl-alt-t and type shell.  
**Note:** You need to replace the ip address (10.0.0.1) with the one from your local lan.  
**Note:** On a reboot the iptables are reset to default, so you will need to reapply it when rebooted.

```
crosh> shell
chronos@localhost / $ sudo iptables -I INPUT 1 -p udp --source 10.0.0.1/255.255.255.0 --dport 1025:65535 -j ACCEPT
chronos@localhost / $ 
```

## Browsing smb shares in the File app from chrome

1. Install [File System for Windows](https://chrome.google.com/webstore/detail/file-system-for-windows/mfhnnfciefdpolbelmfkpmhhmlkehbdf?utm_source=chrome-app-launcher-search) app from the webstore. Source can be found [https://github.com/yoichiro/chromeos-filesystem-cifs](https://github.com/yoichiro/chromeos-filesystem-cifs).  
**Note:** These mounts will only show in the File app in chromeos and not in your chroot.

2. Another way to mount smb shares on your chromebook can be found [https://github.com/divx118/cifs/blob/master/README.md](https://github.com/divx118/cifs/blob/master/README.md). This method uses cifs kernel module and doesn't need to have a chroot setup.  
**Note:** These shares will turn up in the chroot.

## Mounting network shares with autofs

coming soon ...
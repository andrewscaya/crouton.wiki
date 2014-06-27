# Introduction

There's tips for using crouton floating all around the interwebs. This wiki is for collecting them in one space. Anything core to the usage of crouton will probably be moved into the [README](https://github.com/dnschneid/crouton/blob/master/README.md), but device-, environment-, and application- specific usage tips can find a [home](https://github.com/dnschneid/crouton/wiki) here.

## Contributing

Feel free to add your tips and tricks to the wiki.  Do test any commands and scripts you post before submitting them, and try to clean up your instructions.  Don't be surprised or offended when the crouton author(s) and other upstanding community members tweak your tips to make the style consistent, or to work in more general situations.  All tips should be placed in sub-pages, linked in the appropriate category.  It's better to make a separate page for your trick than to have a long page of disparate and unorganized tips, but if you have a bunch of one-liner hints that fit into a coherent group, go ahead and combine them into one page.

# Usage Tips & Tricks

 * [[Keyboard]]: How to install Chromebook keyboard layout, add custom key bindings, etc.
 * [[Languages]]: How to change your language
 * [udev](https://github.com/dnschneid/crouton/wiki/udev%3A-manage-inserted-devices): manage inserted devices
 * [Power Management](https://chrome.google.com/webstore/detail/keep-awake/bijihlabcfdnabacffofojgmehjdielb): Keep System and/or Screen from Sleeping - Install 'Keep Awake' Plugin within ChromeOS and Activate when needed. 

### Custom Keys Bindings via commands
   Settings>Keyboard>Application Shortcuts (Cominations also supported with +)

    xdotool key F11
    xdotool key F12
    xdotool key Delete

Volume Shortcuts (Mute-Vol+/-)

    amixer set Master toggle
    amixer set Master 5%+
    amixer set Master 5%-

## Installer

### Backups
Use `sudo edit-chroot -b nameofchroot` (in a crosh terminal shell) to back up your chroot, and `sudo edit-chroot -r nameofchroot` to restore it.  edit-chroot will warn you if you're clobbering a chroot by restoring, in which case you need to run `sudo edit-chroot -rr nameofchroot` (two r's to confirm that you want to clobber it).  

In the likely event that you run out of drive space on your Chromebook, you can change the source and destination tarball using -f. Use `sudo edit-chroot -f /path/to/folder -b nameofchroot`

If you get an error that the -b option is not available in edit-chroot, it means you need to download the latest version of crouton and use it to update your chroot. The crouton update flag is -u. For example `sudo sh -e crouton -r raring -t xfce -u` could be used to update an existing chroot based on the Raring Release and xfce Target. The update includes a newer version of edit-chroot which support the -b and -r options.

In the event that you want to restore a backup to a stock chromebook (with developer mode enabled) you can use the crouton installer with the -f option specifying the backup's tarball, e.g., `sudo sh -e crouton -r raring -t xfce -f /media/removable/SD\ Card/backup/raring-20130617-1234.tar.gz`

## Devices

### [[Chromebook Pixel]]
### [[Acer C710 (all models)]]
### [[Acer C720/C720P]]

## Distributions

### [[Ubuntu]]

### [[Debian]]

### [[Kali]]

## Desktop Environments

### awesome

** awesome works fine in crouton (added a bashs cript for this: [[get-crouton-awesome.sh]]):**
* Install X11: `sudo sh -e ./crouton -t x11 `
* Enter the chroot: `sudo enter-chroot -n <chrootname>`, name is perhaps `precise`
* Install awesome: `sudo apt-get install awesome`
* Add `exec awesome` to ~/.xinitrc: `echo "exec awesome" > ~/.xinitrc`
* Create configuration directory `mkdir ~/.config/awesome`
* Copy default configuration from /etc/xdg/awesome: `cp /etc/xdg/awesome/* ~/.config/awesome/`
* start as su `sudo su <username>`
* Start X11 to try it out: `xinit`

* Launch awesome directly from the crosh shell: `sudo enter-chroot xinit`
* On Chromebooks, the search key (right below tab) is actually the 'Mod4' key. awesome works with it right out of the box!

## Applications
* [[Printing]]
* [[VPNC]] - connect to VPNs not supported by Chromium OS
* [[Using Cisco AnyConnect VPN with openconnect]]
* [Running servers](https://github.com/dnschneid/crouton/wiki/Running-servers-in-crouton) 
* [[Full Blown Audio Video Workstation using KDE chroot and KXStudio]] 
* [SME Storage Made Easy - package installation for local access](https://github.com/dnschneid/crouton/wiki/SME-Storage-Made-Easy-package-installation-for-local-access)
* [Build kernel headers and install Virtualbox (x86)](https://github.com/dnschneid/crouton/wiki/Build-kernel-headers-and-install-Virtualbox-%28x86%29)
* [Repack kernel to enable VT-x for Virtualbox](https://github.com/dnschneid/crouton/wiki/Repack-kernel-to-Enable-VT_x-for-Virtualbox)
* [Screencasting on a Chromebook](https://github.com/dnschneid/crouton/wiki/Screencasting-on-a-Chromebook)

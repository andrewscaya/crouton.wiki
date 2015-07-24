# Introduction

There's tips for using crouton floating all around the interwebs. This wiki is for collecting them in one space. Anything core to the usage of crouton will probably be moved into the [README](https://github.com/dnschneid/crouton/blob/master/README.md), but device-, environment-, and application- specific usage tips can find a [home](https://github.com/dnschneid/crouton/wiki) here.

## Contributing

Feel free to add your tips and tricks to the wiki.  Do test any commands and scripts you post before submitting them, and try to clean up your instructions.  Don't be surprised or offended when the crouton author(s) and other upstanding community members tweak your tips to make the style consistent, or to work in more general situations.  All tips should be placed in sub-pages, linked in the appropriate category.  It's better to make a separate page for your trick than to have a long page of disparate and unorganized tips, but if you have a bunch of one-liner hints that fit into a coherent group, go ahead and combine them into one page.

# Usage Tips & Tricks

 * [[Security]]: A bit about crouton security and why you should enable encryption.
 * [[Keyboard]]: How to install Chromebook keyboard layout, add custom key bindings, etc.
 * [[Languages]]: How to change your language
 * [udev](https://github.com/dnschneid/crouton/wiki/udev%3A-manage-inserted-devices): manage inserted devices
 * Power Management: Keep the system and/or screen from sleeping:
    * Disable the screen saver (usually xscreensaver) in Linux
    * Turn off screenblanking [using the `xset` command](http://www.linuxquestions.org/questions/linux-general-1/how-to-disable-screen-blanking-in-x-175011/).
    * Install ['Keep Awake' plugin](https://chrome.google.com/webstore/detail/keep-awake/bijihlabcfdnabacffofojgmehjdielb) within ChromeOS and activate when needed.
    * Disable idle or lid close suspend with [power manager overrides](https://github.com/dnschneid/crouton/wiki/Power-manager-overrides)
 * [Autostart Chroot](https://github.com/dnschneid/crouton/wiki/Autostart-crouton-chroot-at-ChromeOS-startup): Start a crouton chroot automagically when ChromeOS starts.
 * [[Audio]]: Some notes about audio in crouton, and how it (literally) plays with Chromium OS.
 * [[Sharing-files-and-folders]]: Edit `/etc/crouton/shares` to share things with ChromeOS.

### Custom Keys Bindings via commands
   Settings>Keyboard>Application Shortcuts (Combinations also supported with +)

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

Be aware that the backup file is automatically placed into your Downloads folder. If you are in guest mode there will not be enough space there. Instead, be sure to log in before you run a backup so you can use your hard drive space.

Once the backup of your chroot has completed, it is placed in your ~/Downloads folder by default. It is important to immediately move not only your chroot backup file, but all files in your ~/Downloads folder that are not backed up to either removable storage such as USB drives, and/or cloud storage. The reason why it is so important to move your chroot, and the contents of the ~/Downloads folder is that in some cases your ~/Downloads folder may not retain all of your files, and may in extreme cases be subject to overwriting, like a system /tmp directory. Also, in the event that you need to perform a Powerwash on the system, the contents of your ~/Downloads directory will not be recoverable.

Keep in mind that in most cases, your ~/Downloads directory is accessible from your chroot's /home/username/Downloads directory, in addition and is also likely shared with Chromium OS's Downloads folder. So it is very likely while using your chroot, or Chromium OS, that you may have some important user content in this directory, and it is NOT backed up during a regular chroot backup. Don't forget to back this special shared directory separately.

After backing up your chroot, save the compressed tar file of the chroot to a safe off-line USB device, network storage, or cloud storage, as well as the contents of your ~/Downloads folder. You may wish to make a USB restore image file as well, so if you need to revert to the exact system, chroot, and ~/Downloads data state of your backup, you will be able to in the future.

In the likely event that you run out of drive space on your Chromebook, you can change the source and destination tarball using -f. Use `sudo edit-chroot -f /path/to/folder -b nameofchroot` and then reconcile and restore your backed up ~/Downloads folder.

If you get an error that the -b option is not available in edit-chroot, it means you need to download the latest version of crouton and use it to update your chroot. The crouton update flag is -u. For example `sudo sh -e crouton -r raring -t xfce -u` could be used to update an existing chroot based on the Raring Release and xfce Target. The update includes a newer version of edit-chroot which support the -b and -r options.

In the event that you want to restore a backup to a stock chromebook (with developer mode enabled) you can use the crouton installer with the -f option specifying the backup's tarball, e.g., `sudo sh -e crouton -r raring -t xfce -f /media/removable/SD\ Card/backup/raring-20130617-1234.tar.gz`

## Devices

### [[Chromebook Pixel]]
### [[Acer C710 (all models)]]
### [[Acer C720/C720P]]
### [[ASUS C200]]
#### For a list of all or most Chromebook models, features and comparisons, see:  
- '[Chromebook Models](http://en.wikipedia.org/wiki/Chromebook#Chromebook_models)' from the en.wikipedia.org wiki
- '[The Google Chromebook Comparison Chart](http://prodct.info/chromebooks/#f&)' from product.info

## Distributions

### [[Ubuntu]]

### [[Debian]]

### [[Kali]]

## Desktop Environments

### [[awesome]]
### [[i3]]
### [[crouton in a Chromium OS window (xiwi)]]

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
* [Ripping CDs on a Chromebook](https://github.com/dnschneid/crouton/wiki/Ripping-CDs)
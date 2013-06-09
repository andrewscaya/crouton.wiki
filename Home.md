# Introduction

There's tips for using crouton floating all around the interwebs. This wiki is for collecting them in one space. Anything core to the usage of crouton will probably be moved into the [README](https://github.com/dnschneid/crouton/blob/master/README.md), but device-, environment-, and application- specific usage tips can find a [home](https://github.com/dnschneid/crouton/wiki) here.

## Contributing

Feel free to add your tips and tricks to the wiki.  Do test any commands and scripts you post before submitting them, and try to clean up your instructions.  Don't be surprised or offended when the crouton author(s) and other upstanding community members tweak your tips to make the style consistent, or to work in more general situations.  All tips should be placed in sub-pages, linked in the appropriate category.  It's better to make a separate page for your trick than to have a long page of disparate and unorganized tips, but if you have a bunch of one-liner hints that fit into a coherent group, go ahead and combine them into one page.

# Usage Tips & Tricks

## Installer

### Backups
*NOTE: be sure the chroot isn't running when you back it up, or you will have a bad time.*
```
sudo tar -cjf ~/Downloads/nameofchroot.tar.bz2 -C /usr/local/chroots nameofchroot
```
You can restore it later using
```
sudo tar -xf ~/Downloads/nameofchroot.tar.bz2 -C /usr/local/chroots
```
although you may want to run `sudo delete-chroot nameofchroot` first to make sure nothing is there when you extract it.
## Devices
### [[Chromebook Pixel]]

## Distributions

## Desktop Environments

### XFCE

* Special characters not showing in Vim, Terminal and other app?

```sh   
      export LANG=en_US.UTF-8
```

### awesome

* awesome works fine in crouton:
  1. Install X11: `sudo sh -e ./crouton -t x11 `
  2. Enter the chroot: `sudo enter-chroot`
  3. Install awesome: `sudo apt-get install awesome`
  4. Add `exec awesome` to ~/.xinitrc: `echo "exec awesome" > ~/.xinitrc`
  5. Copy default configuration from /etc/xdg/awesome: `cp -r /etc/xdg/awesome ~/.config/`
  6. Start X11 to try it out: `xinit`

* Launch awesome directly from the crosh shell: `sudo enter-chroot xinit`
* On Chromebooks, the search key (right below tab) is actually the 'Mod4' key. awesome works with it right out of the box!

## Applications
* [[Printing]]
* [[VPNC]] - connect to VPNs not supported by Chromium OS
* [Running servers](https://github.com/dnschneid/crouton/wiki/Running-servers-in-crouton) 
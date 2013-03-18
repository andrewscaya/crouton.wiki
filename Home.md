# Introduction

There's tips for using crouton floating all around the interwebs. This wiki is for collecting them in one space. Anything core to the usage of crouton will probably be moved into the [README](https://github.com/dnschneid/crouton/blob/master/README.md), but device-, environment-, and application- specific usage tips can find a [home](https://github.com/dnschneid/crouton/wiki) here.

## Contributing

Feel free to add your tips and tricks to the wiki.  Do test any commands and scripts you post before submitting them, and try to clean up your instructions.  Don't be surprised or offended when the crouton author(s) and other upstanding community members tweak your tips to make the style consistent, or to work in more general situations.  All tips should be placed in sub-pages, linked in the appropriate category.  It's better to make a separate page for your trick than to have a long page of disparate and unorganized tips, but if you have a bunch of one-liner hints that fit into a coherent group, go ahead and combine them into one page.

# Usage Tips & Tricks

## Installer

### Backups
*NOTE: be sure the chroot isn't running when you back it up, or you will have a bad time.*
```
tar -cjf ~/Downloads/nameofchroot.tar.bz2 -C /usr/local/chroots nameofchroot
```
You can restore it later using
```
tar -xf ~/Downloads/nameofchroot.tar.bz2 -C /usr/local/chroots
```
although you may want to run `delete-chroot nameofchroot` first to make sure nothing is there when you extract it.
## Devices
### Chromebook Pixel
If you're using the Pixel, you'll need to make a [[few modifications|Chromebook Pixel]]. You can install [[Ubuntu natively|Chromebook Pixel (Native Enhancements)]]. 

### CR-48
The CR-48 touchpad does not function without the addition of Xephyr. This also kills 3D acceleration.
To enable:
`sudo sh -e ~/Downloads/crouton -t xephyr,xfce -u`

## Distributions

## Desktop Environments

### XFCE

* Special characters not showing in Vim, Terminal and other app?

```sh   
      export LANG=en_US.UTF-8
```

### Awesome

* we can get awesome running under crouton, pretty awesome!
Here are some steps (some are just lazy hacks)

 1. make a copy of the startxfce4 (the one under chroot ), rename to startawesome, replace any xfce4 string there to 'awesome'
 2. add the following xinitrc to ... chroot/precise/home/your_user_name/.config/awesome/ folder http://awesome.naquadah.org/wiki/Autostart 
    for now, I just used the traditional way, disable the other relevant lines such as audio etc
 3. now enter sudo enter-chroot startawesome it simply works.

* on chromebook, the search key (right below tab) is actually the 'Mod4' key. awesome works with it right out of box!

## Applications
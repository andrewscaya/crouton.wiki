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

### Awesome

* we can get awesome running under crouton, pretty awesome!

1) Install x11 from instructions. 

``` $ sudo sh -e ./crouton -t x11 ```

2) enter chroot. 

``` $ sudo enter-chroot ```

3) install awesome. 

``` $ sudo apt-get install awesome ```

4) add exec awesome to ~/.xinitrc

``` $ echo "exec awesome" > ~/.xinitrc ```

5) copy default conf from /etc/xdg/awesome

``` $ mkdir ~/.config ```

``` $ mkdir ~/.config/awesome ```

``` $ cp -r /etc/xdg/awesome ~/.config/awesome/. ```

6) startx

``` $ xinit ```


from crosh shell

```$ sudo enter-chroot xinit ```

* on chromebook, the search key (right below tab) is actually the 'Mod4' key. awesome works with it right out of box!

## Applications
* [[Printing]]
* [[VPNC]] - connect to VPNs not supported by Chromium OS
* [Running servers](https://github.com/dnschneid/crouton/wiki/Running-servers-in-crouton) 
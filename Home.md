# Introduction

There's tips for using crouton floating all around the interwebs. This wiki is for collecting them in one space. Anything core to the usage of crouton will probably be moved into the [README](https://github.com/dnschneid/crouton/blob/master/README.md), but device-, environment-, and application- specific usage tips can find a [home](https://github.com/dnschneid/crouton/wiki) here.

## Contributing

Feel free to add your tips and tricks to the wiki.  Do test any commands and scripts you post before submitting them, and try to clean up your instructions.  Don't be surprised or offended when the crouton author(s) and other upstanding community members tweak your tips to make the style consistent, or to work in more general situations.  All tips should be placed in sub-pages, linked in the appropriate category.  It's better to make a separate page for your trick than to have a long page of disparate and unorganized tips, but if you have a bunch of one-liner hints that fit into a coherent group, go ahead and combine them into one page.

# Usage Tips & Tricks

## Installer

## Devices
### Chrome Pixel
The Pixel is fully supported by crouton with only a few minor caveats you need to keep in mind.

When issuing the command to build your chroot, you will want to add `-t touch` to your command. If you are adding a desktop environment target such as Xfce or Unity, you can combine it with touch via something like `-t touch,xfce`.

Be aware that until your favorite window manager supports high-DPI displays, results may vary.  Users are having good luck using Xfce with a few minor tweaks:

#### Option #1 change dpi settings
Support for dpi changes are quite spotty... but this way you get to keep text sharp.

 1. In Xfce, right-click the desktop and choose Desktop Settings.
 2. In Icons tab, increase the icon size. Recommended: 72.
 3. Close the window.
 4. Right-click the desktop and choose Applications > Settings > Appearance.
 5. In the Icons tab, select Humanity, Humanity-Dark, or Tango. GNOME icons are not resolution independent.
 6. In Fonts tab, enable Custom DPI and set it to 150, or adjust to your liking.
 7. Close window.
 8. Right-click the desktop and choose Applications > Settings > Panel.
 9. Use the slider to increase the size of the panel.  Recommended for ease of touch: 72.
 10. Close the window.

#### Option #2 change resolution
Trades the extreme definition for more a typical resolution that works perfectly with any window manager.
http://pastebin.com/NKvgvHzY

#### known Chromebook Pixel issues
* Back lighting does not work
* Supported resolutions missing from display settings
* Volume keys, and brightness keys default to function keys.

This should give you an interface normal humans are capable of working with. If you have any more tips, please share them!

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
All Chromebooks provide some 3D hardware acceleration in Chrome OS. However, experience with crouton chroot varies depending on the release chosen and the type of hardware.

### Haswell-based Chromebooks
(e.g. Acer C720)

Haswell-based Chromebook require updated drivers to support 3D acceleration.

Working releases:
* Ubuntu 12.04 (`precise`): crouton automatically updates drivers)
* Ubuntu >=13.10 onwards (`saucy`/`trusty`).
* Debian `jessie`/`sid`

Releases that do not work:
* `kali`: Based on Ubuntu 12.04. Feel free to come up with a fix.
* `wheezy`: There is no backported drivers as of now.

### Intel-based Chromebooks on kernel 3.4
(e.g. Acer C710)

mario is an exception, it works accross the board

### ARM-based Chromebooks

No support at all.

### Tools to check

Figure out the PCI id of the device:
```
cat /sys/class/graphics/fb0/device/vendor
cat /sys/class/graphics/fb0/device/device
```

Check if hardware acceleration works:
```
glxinfo
xdriinfo
glxgears -info
```
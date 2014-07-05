All Chromebooks provide some 3D hardware acceleration in Chrome OS. However, experience with crouton chroot varies depending on the release chosen and the type of hardware.

### Haswell/Bay Trail-based Chromebooks
(e.g. Acer C720 `peppy`, ASUS Chromebook C200 `squawks`)

Haswell-based Chromebook require updated drivers to support 3D acceleration.

Working releases:
* Ubuntu 12.04 (`precise`): crouton automatically install backported drivers
* Ubuntu >=13.10 onwards (`saucy`/`trusty`).
* Debian `jessie`/`sid`

Releases that do not work:
* `kali`: Based on Ubuntu 12.04. Feel free to come up with a fix.
* Debian `wheezy`: There is no backported drivers provided by Debian, so this will probably never be supported.

### Intel-based Chromebooks on kernel 3.4
(e.g. Acer C710 `parrot`)

OpenGL mesa drivers version >=9 require kernel >=3.6 to work on i965-based hardware (e.g. Sandy/Ivy Bridge).

Working releases:
* Ubuntu 12.04 (`precise`), and `kali`
* Debian `wheezy`

Releases that do not work:
* Ubuntu >=13.10 onwards (`saucy`/`trusty`).
* Debian `jessie`/`sid`

Cr-48 `x86-mario` is an exception, it works accross the board, as it uses a much older chip (`i915` driver).

### Chromebook Pixel

Should work fine on all releases (it does not use kernel 3.4, nor is Haswell-based).

### ARM-based Chromebooks

No support at all, the hardware only supports OpenGL ES actually.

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
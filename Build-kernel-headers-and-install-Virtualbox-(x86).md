## General info

This guide is tested on a [HP chromebook 14](http://www.google.nl/intl/en/chrome/devices/hp-14-chromebook.html#specs) which has a Intel Celeron 2955U CPU. However it should work for any x86 chromebook. Just be sure you clone the right kernel source for your device. 
For installing virtualbox we need kernel headers package to compile the virtualbox modules. However there are no kernel headers available to install that work with the kernel of your chromebook. That is why we need to build our own. In the section below we explain how you can do that. 

## Getting the kernel source

The kernel source can be found in the [git](https://chromium.googlesource.com/chromiumos/third_party/kernel-next/). You have to know on which branch you are. Branches can be identified with chromeos-<version> where version is your kernel version.
**Note:** Older devices will use "kernel" instead of "kernel-next".
On the HP chromebook 14 I have kernel 3.8.11 so I need the chromeos-3.8 branche.

First we need some tools installed on our chroot. I did this on a precise with xfce chroot, but it should also work on others.

`$ sudo apt-get install git-core make kernel-package` 

Cloning the kernel branche chromeos-3.8 in our home folder

`$ cd ~`

`$ git clone https://chromium.googlesource.com/chromiumos/third_party/kernel-next -b chromeos-3.8`

Before we start building we need to setup our kernel config more info can be found [here](http://dev.chromium.org/chromium-os/how-tos-and-troubleshooting/kernel-configuration)

First I disabled the -Werror, because I got one small problem when building some wifi module. This could be the problem of the gcc compiler I used.
Just use your favorite text editor and edit "chromeos/config/base.config" in the kernel-next dir.

`$ cd kernel-next`

`$ vi chromeos/config/base.config`

Search for CONFIG_ERROR_ON_WARNING=y and make it CONFIG_ERROR_ON_WARNING=n

Look at which flavour you need for your chromebook. We have x86_64 so we setup the config for chromeos-intel-pineview

`$ ./chromeos/scripts/prepareconfig chromeos-intel-pineview`

`$ make oldconfig`

more to come ...


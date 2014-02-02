## General info

This guide is tested on an [HP chromebook 14](http://www.google.nl/intl/en/chrome/devices/hp-14-chromebook.html#specs) which has an Intel Celeron 2955U CPU. However it should work for any x86 chromebook. Just be sure you clone the right kernel source for your device.   
For installing virtualbox we need a kernel headers package to compile the virtualbox modules. However there are no kernel headers available to install that work with the kernel of your chromebook. That is why we need to build our own. In the section below we explain how you can do that. 

## Getting the kernel source

There's [a git repo](https://chromium.googlesource.com/chromiumos/third_party/kernel-next/) where the kernel sources can be found, but you have to know which branch you're on. Branches can be identified by chromeos-**_version_** where version is your kernel version.  
On the HP chromebook 14 I have kernel 3.8.11 so I need the chromeos-3.8 branch.

**Note:** Older devices will use "kernel" instead of "kernel-next".  

First we need some tools installed in our chroot. I did this on a precise with xfce chroot, but it should also work on others.

**Note:** All the shell commands on this page need to be done in the shell of your chroot if not specified otherwise.

```
$ sudo apt-get install git-core make kernel-package
```
Cloning the kernel branch chromeos-3.8 to our home folder.

```
$ cd ~
$ git clone https://chromium.googlesource.com/chromiumos/third_party/kernel-next -b chromeos-3.8
```

Before we start building we need to setup our kernel config. More info can be found [on the chromium dev pages](http://dev.chromium.org/chromium-os/how-tos-and-troubleshooting/kernel-configuration)

First I had to run with -Werror, because I got one small problem when building some wifi module. This could be a problem with the gcc compiler I used.  
Just use your favorite text editor and edit "chromeos/config/base.config" in the kernel-next dir.

```
$ cd kernel-next
$ vi chromeos/config/base.config
```

Search for CONFIG_ERROR_ON_WARNING=y and make it CONFIG_ERROR_ON_WARNING=n

If you want to build extra modules that are in the kernel source, now is the time to enable them.
For example say we want to build binfmt_misc.ko
Search for  "CONFIG_BINFMT_MISC" in chromeos/config/base.config. It should say
```
# CONFIG_BINFMT_MISC is not set
```
Change it to
```
CONFIG_BINFMT_MISC=m
```
**Note:** "m" stands for a separate module, if you choose "y" it will be build in the kernel. When build in the kernel, we can't use it. You will always need to choose "m" for a separate module so we can load and unload it.  
Now prepare the kernel config.   
Look at which flavor you need for your chromebook. We have x86_64 so we setup the config for chromeos-intel-pineview.  
More info on which flavor to choose see the kernel config info site mentioned above.
 

```
$ ./chromeos/scripts/prepareconfig chromeos-intel-pineview
$ make oldconfig
```

For [building kernel header and kernel image](https://github.com/dnschneid/crouton/wiki/_preview#wiki-building-kernel-headers-and-kernel-image) continue below, for building your modules jump to [Building kernel modules](https://github.com/dnschneid/crouton/wiki/_preview#wiki-building-kernel-modules)
## Building kernel headers and kernel image

Now we can start building kernel_headers and kernel_image. Note that this will take some time.

```
$ make-kpkg --rootcmd fakeroot kernel_image kernel_headers
```

After it is finished without errors you should now see two *.deb files in the directory above kernel-next. If you followed this guide to the letter it should be your home dir.

```
$ ls -al ~ | grep .deb
-rw-r--r--  1 root    root    8340026 Dec 27 18:08 linux-headers-3.8.11_3.8.11-10.00.Custom_amd64.deb
-rw-r--r--  1 root    root    7656850 Dec 27 18:07 linux-image-3.8.11_3.8.11-10.00.Custom_amd64.deb
```

## Building kernel modules

Now we can start building kernel modules. Note that this will take some time.

```
$ make
```
When it is finished without errors, you can list the build modules with in our case binfmt_misc.ko.
```
$ find ./ -name *.ko|grep binfmt
./fs/binfmt_misc.ko
```
To install the modules in your chroot you can use.  
**Note:** You will have to umount /lib/modules before doing this. See [Unmount /lib/modules on enter chroot](https://github.com/dnschneid/crouton/wiki/_preview#wiki-unmount-libmodules-on-enter-chroot)
 
```
$ sudo make modules_install
$ sudo depmod -a
```
This will install all modules in INSTALL_MOD_PATH which is by default /lib/modules/_**kernel version**_ in our case /lib/modules/3.8.11.  
When you want to install it in a different path, to copy it to another chroot then change the INSTALL_MOD_PATH variable as follows.  
As an example we use "tmp" directory in our kernel source directory.
```
$ export INSTALL_MOD_PATH="./tmp"
$ make modules_install
```

## Unmount /lib/modules on enter chroot

Before we can install we need to unmount /lib/modules which is bind mounted in enter-chroot.   
This can be done in rc.local.

Create the following /etc/rc.local or add this to your /etc/rc.local if you already have one. 

```bash
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# unmount bindmounts /lib/modules from enter-chroot
for m in `cat /proc/mounts | /usr/bin/cut -d ' ' -f2 | grep /lib/modules| grep -v "^/$" `; do
        umount "$m"
done
echo 0
```

Also be sure to change the execution bit 
```
$ sudo chmod +x /etc/rc.local
```
You can now logout and login again in your chroot to see if the script rc.local works.  
If all is well, everything in /lib/modules is unmounted.  
You can check this with the following.
```
$ cat /proc/mounts | grep /lib/modules
```

## Installing kernel headers/image and load vboxdrv
 
We need to disable module_locking for loading the kernel modules and actually load the modules.  
This can also be done in rc.local.

Add the following to your created /etc/rc.local before "exit 0"

```bash
# disable module locking and try to load vboxdrv
if [ -f /etc/init.d/vboxdrv ]; then
	chmod 0666 /sys/module/lsm/parameters/module_locking
	echo 0 > /sys/module/lsm/parameters/module_locking

	/etc/init.d/vboxdrv start

	i="0"
	while [ $i -lt 5 ]; do
		loaded=$( cat /proc/modules|grep -o vboxdrv ) || loaded="empty"
		if [ "$loaded" = "vboxdrv" ]; then
			break
		fi	
		sleep 1
		i=$((i+1))
	done
	echo 1 > /sys/module/lsm/parameters/module_locking
	chmod 0400 /sys/module/lsm/parameters/module_locking
fi


```

We can now install our two deb files.  

```
sudo dpkg -i linux-image-3.8.11_3.8.11-10.00.Custom_amd64.deb
sudo dpkg -i linux-headers-3.8.11_3.8.11-10.00.Custom_amd64.deb
```

You can [download virtualbox](https://www.virtualbox.org/wiki/Linux_Downloads) and install it.
After installing, logout of your chroot and log back in. Virtualbox drivers should now be loaded. You can check it by looking at lsmod or cat /proc/modules.

**Note:** The vboxdrv will stay loaded when you log out of your chroot.  
You can unload it before logging out with

```
$ sudo /etc/init.d/vboxdrv stop
```
Or in a chronos shell

```
$ sudo /sbin/rmmod vboxpci
$ sudo /sbin/rmmod vboxnetadp
$ sudo /sbin/rmmod vboxnetflt
$ sudo /sbin/rmmod vboxdrv
```

## Loading kernel modules

We need to disable module_locking for loading the kernel modules and actually load the modules.  
This can also be done in rc.local.  
Add the following to your created /etc/rc.local before "exit 0"

```bash
# disable module locking and try to load module
if [ -f /lib/modules/3.8.11/kernel/fs/binfmt_misc.ko ]; then
	chmod 0666 /sys/module/lsm/parameters/module_locking
	echo 0 > /sys/module/lsm/parameters/module_locking
        modprobe binfmt_misc

	i="0"
	while [ $i -lt 5 ]; do
		loaded=$( cat /proc/modules|grep -o binfmt_misc ) || loaded="empty"
		if [ "$loaded" = "binfmt_misc" ]; then
			break
		fi	
		sleep 1
		i=$((i+1))
	done
	echo 1 > /sys/module/lsm/parameters/module_locking
	chmod 0400 /sys/module/lsm/parameters/module_locking
fi


```


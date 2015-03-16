To change the boot command line there is no need to pack/repack the kernel to change the boot command line like described below the 2 horizontal rules.  
It can be done with `make_dev_ssd.sh`  
 
**Note:** Commands need to be executed in a crosh shell.  
**Note:** After a chromeos update you will need to do this again.  
  
We need to know which kernel partition will be used on a reboot.  
First we will list all the kernel partitions with:
```
$ sudo cgpt show /dev/sda -qn|grep "FE3A2A5D-4F32-41A7-B725-ACCC3285A309"
```
The third number row is the partition nummber. Now we can show which priority it has with:
```
$ sudo cgpt show /dev/sda -i 2 -P
``` 
The "2" in the example is the partition number. The output is a number between 0 and 15. 0 the kernel is not bootable, then the higher the number the higher the priority. The kernel with the highest priority will be booted first.  
For more info about chromeos partitions see [chromiumos-design-docs/disk-format](http://www.chromium.org/chromium-os/chromiumos-design-docs/disk-format)  
Let's say our kernel with the highest priority will be kernel A partition 2. If yours is different then replace the "2" in the example commands with your kernel partition number.  

First we save the config of kernel A which is on partition 2
```
$ sudo /usr/share/vboot/bin/make_dev_ssd.sh --save_config /tmp/x --partitions 2
```
This will give you the following output
```
Saving Kernel A config to /tmp/x.2
(Kernels have not been resigned.)
```
You see it will create the file /tmp/x.2 you can edit this file and add `disablevmx=off` to enable VT_x, if you also want to disable module_locking so you are able to load modules outside the rootfs you need to also add `lsm.module_locking=0`.  
After saving the file you need to set the new config with
```
$ sudo /usr/share/vboot/bin/make_dev_ssd.sh --set_config /tmp/x --partitions 2
```
You should get the following output
```
Kernel A: Replaced config from /tmp/x.2
Backup of Kernel A is stored in: /mnt/stateful_partition/backups/kernel_A_20150208_223837.bin
Kernel A: Re-signed with developer keys successfully.
Successfully re-signed 1 of 1 kernel(s)  on device /dev/sda.
```
Now be sure to disable verified boot, if you don't it will try to boot kernel B which is on partition 4. When that is also not signed you will need to reinstall chromeos, or if you were lucky as me and had usb boot enabled you could dd back the backup kernel to /dev/sda2 or mmcblk0p2.  
Disabling verified boot
```
$ sudo crossystem dev_boot_signed_only=0
```
ALSO SET THE BELOW ELSE CROUTON WILL SET dev_boot_signed_only to 1 again.
```
$ sudo crossystem dev_boot_usb=1 dev_boot_legacy=1
```


***
I leave the below here for now, could be handy to know how to pack/repack the kernel.
***


Thanks to juancferrer.

1.Open a shell on your Chrome OS

**2.Disable verified boot :**
(You could do this later, but you have to do this before step 10. It won't boot up otherwise.)
>**sudo crossystem dev_boot_signed_only=0**

3.Change current directory to `Downloads` as a temporary folder:
> cd ~/Downloads/

4.Copy the existing kernel into a file:
>sudo dd if=/dev/sda2 of=kernel2<br>
>sudo dd if=/dev/sda4 of=kernel4

5.Get the kernel configuration:
>vbutil_kernel --verify kernel2 --verbose | tail -1 > vmxoff-config2.txt<br>
>vbutil_kernel --verify kernel4 --verbose | tail -1 > vmxoff-config4.txt

6.Add 'disablevmx=off' to the config line:
>sed -i -e 's/$/ disablevmx=off/' vmxoff-config2.txt<br>
>sed -i -e 's/$/ disablevmx=off/' vmxoff-config4.txt

7.Repack the kernels:
>vbutil_kernel --repack repacked2 
    --signprivate /usr/share/vboot/devkeys/kernel_data_key.vbprivk 
    --keyblock /usr/share/vboot/devkeys/kernel.keyblock 
    --oldblob kernel2 
    --config vmxoff-config2.txt

>vbutil_kernel --repack repacked4 
    --signprivate /usr/share/vboot/devkeys/kernel_data_key.vbprivk
    --keyblock /usr/share/vboot/devkeys/kernel.keyblock
    --oldblob kernel4
    --config vmxoff-config4.txt

8.Verify the new kernels (You should see `Body verification succeeded`):
>vbutil_kernel --verify repacked2 --verbose<br>
>vbutil_kernel --verify repacked4 --verbose

9.Copy the kernels back:
>sudo dd if=repacked2 of=/dev/sda2<br>
>sudo dd if=repacked4 of=/dev/sda4

10.Reboot, and enjoy VT-x extensions
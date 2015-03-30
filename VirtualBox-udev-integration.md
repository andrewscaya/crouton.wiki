**NOTE! I installed VirtualBox through the Ubuntu Repository, so if you did not you will need to change a few things.**

Once you have Virtual Box installed, you may notice that you are unable to access USB devices. This is because udev is running outside the crouton, and VBox is inside. Before this, you should get udev working based on [this wiki page](https://github.com/dnschneid/crouton/wiki/udev:-manage-inserted-devices).

For those who don't know, Virtual Box handles USB access like so:  
1. USB device plugged in  
2. Udev rule (40-virtualbox.rules) is activated  
3. Runs VBoxCreateUSBNode.sh (in /lib/udev/)  
4. Creates /dev/vboxusb folder structure with USB device nodes  
5. Sets permissions and root:vboxusers ownership  
6. Virtual Box reads /dev/vboxusb  

So there are 2 issues. First, udev expects the script at `/lib/udev/VBoxCreateUSBNode.sh`, it is at `/run/crouton/.../lib/udev/VBoxCreateUSBNode.sh`
To fix this, copy the file out of the chroot.

From inside the crouton

    $ cp /lib/udev/VBoxCreateUSBNode.sh ~/Downloads/

Then from outside the chroot (chrome OS shell)  

    $ sudo mv ~/Downloads/VBoxCreateUSBNode.sh /lib/udev/
    $ sudo chmod 755 /lib/udev/VBoxCreateUSBNode.sh
    $ sudo chown root:root /lib/udev/VBoxCreateUSBNode.sh

The second issue is that the group vboxusers does not exist outside the crouton, so we must set the group ownership based on GID, not group name.

First, find the group ID of vboxusers

    $ cat /etc/group | grep vboxusers
    vboxusers:x:126:

The 3-digit number is the GID. Mine was 126. Now edit `/lib/udev/40-virtualbox.rules`

    $ sudo nano /lib/udev/40-virtualbox.rules

Replace `vboxusers` at the end of the first two lines with the GID (ex: 126). When done, my rules file looked like this:

    SUBSYSTEM=="usb_device", ACTION=="add", RUN+="VBoxCreateUSBNode.sh $major $minor $attr{bDeviceClass} 126"
    SUBSYSTEM=="usb", ACTION=="add", ENV{DEVTYPE}=="usb_device", RUN+="VBoxCreateUSBNode.sh $major $minor $attr{bDeviceClass} 126"
    SUBSYSTEM=="usb_device", ACTION=="remove", RUN+="VBoxCreateUSBNode.sh --remove $major $minor"
    SUBSYSTEM=="usb", ACTION=="remove", ENV{DEVTYPE}=="usb_device", RUN+="VBoxCreateUSBNode.sh --remove $major $minor"

Now we have to load the udev rule to activate the script. Just copy the Rule from `/lib/udev/` to `/etc/udev`.  
in crouton:
 
    $ sudo cp /lib/udev/rules.d/40-virtualbox.rules /etc/udev/rules.d/

Finally, add youself to the `vboxusers` group.

    $ sudo adduser `whoami` vboxusers
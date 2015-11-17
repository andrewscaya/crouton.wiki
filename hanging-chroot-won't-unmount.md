So I'm sort of new to the reporting thing; apologies if I'm violating any etiquette re: where/how I post this.

Background: I was curious, making gdb debug dumps and prodding them with a hex editor because why not? Attached it to a running flash plugin (THIS is why not) and the chroot is now impressively locked up - not a black screen, it looks perfectly normal at first glance and the mouse cursor moves, but xfce window/desktop/panels won't respond. ChromeOS side is still functional.

Tried to unmount nicely and was rebuffed. The readout looks like what others w/ unmounting issues [have gotten before](https://github.com/dnschneid/crouton/issues/1456) but since the session went rogue beforehand, I'm not sure its the same category (or that it's even an 'issue' - like, major hanging process in the chroot, of course it'd be in use? seems logical). I'll try unmount -f next but just in case the nice way is supposed to be able to handle this situation, here's the output/crouton version.

    chronos@localhost / $ sudo unmount-chroot -p xfcechroot
    19656 su -s /bin/sh -c export SHELL='/bin/bash';'exec' 'startxfce4'  - andrea
    Not unmounting /mnt/stateful_partition/crouton/chroots/xfcechroot as another instance is using it.
    chronos@localhost / $ sudo enter-chroot -n xfcechroot
    Entering /mnt/stateful_partition/crouton/chroots/xfcechroot...
    (xfcechroot)andrea@localhost:~$ croutonversion
    crouton: version 1-20151104200003~master:2a1fc9da
    release: trusty
    architecture: amd64
    xmethod: xiwi
    targets: xfce,xiwi
    host: version 7390.68.0 (Official Build) stable-channel gandof 
    kernel: Linux localhost 3.14.0 #1 SMP Thu Nov 5 13:06:47 PST 2015 x86_64 x86_64 x86_64 GNU/Linux
    freon: yes
    (xfcechroot)andrea@localhost:~$ exit
    logout
    Not unmounting /mnt/stateful_partition/crouton/chroots/xfcechroot as another instance is using it.
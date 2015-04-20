
# Access audio hardware directly
For most use cases, audio can be easily set up with CRAS; `ALSA to CRAS` is supported out of the box, and `JACK to CRAS` can be set up via [these steps](https://github.com/dnschneid/crouton/issues/826#issuecomment-43496827).

However, direct access to your audio hardware can a little work.

### note:
Tested on Chromebook Pixel 2015,  no DE (x11 + xmonad), trusty upgraded to utopic. Your setup may be different, so YMMV: modify the following steps appropriately.

---

## ALSA to hardware

### permissions
On your chroot, add yourself to the `hwaudio` group.
```
sudo usermod -a -G hwaudio "$USER"
```
Log out and log back in. Test:
```
$ groups
slee2 hwaudio video sudo plugdev audio input
```

### override default alsa configs

On your chroot, run `cat /proc/asound/cards`. 

You should see something like this:
```
 0 [HDMI           ]: HDA-Intel - HDA Intel HDMI
                      HDA Intel HDMI at 0xe1218000 irq 65
 1 [bdwrt5677      ]: bdw-rt5677 - bdw-rt5677
                      bdw-rt5677
```

`bdwrt5677` is the name of the Pixel 2015's audio device. To override crouton's audio settings, create the file `~/.asoundrc` with the following contents, replacing `bdwrt5677` with the name of your audio device:

```
# ~/.asoundrc
# overrides default alsa settings
# To revert back to CRAS, change "card bdwrt5677" with "card cras"

pcm.!default { 
    type hw
    card bdwrt5677
}

ctl.!default { 
    type hw
    card bdwrt5677
}
```
### stop cras

Make sure you've stopped CRAS, or else it will hold on to your audio device. In either ChromeOS or your chroot, run `sudo stop cras`. 

Test via `ps -aux | grep '/usr/bin/cras'`

#### test
Test ALSA with `alsamixer`. If you see the controls for your hardware device and not CRAS, you are set!
To go back to running audio on ChromeOS CRAS, run 'sudo start cras'. 

---
## JACK to hardware

I found jack2 to be a PITA with various dbus issues, so the following instructions are for jack1:

#### set up alsa
Make sure ALSA is able to talk directly to your hardware (via the steps above), as you will be running ALSA as your JACK driver backend.

Make sure CRAS is stopped: `sudo stop cras`

#### set up realtime permissions

On ubuntu, the jack installation should bring up a prompt if realtime access should be enabled.
If you missed it, re-run it with `sudo dpkg-reconfigure -p high jackd`. This creates a a file at `/etc/security/limits.d/audio.conf` with PAM rules granting your user to unlimited memory access and higher CPU priorities.

You can also do this manually, appending the following lines to the bottom of your `/etc/security/limits.conf`:
```
@audio -  rtprio     95
@audio -  memlock    unlimited
```

Make sure PAM is enabled at login. The following is taken from the [arch linux wiki](https://wiki.archlinux.org/index.php/Realtime_process_management#Tips_and_tricks)



Download jackd1: `sudo apt-get install jackd1`.
You may need to remove jackd2.

Either with `qjackctl` or the  `jackd` via cli, set your device to `hw:bdwrt5677` or whatever your audio device is called. You may have to fiddle with the settings/parameters, as some options JACK allows will not compatible with your device.

Example `~/.jackdrc` after configuration in qjackctl:
```
/usr/bin/jackd -dalsa -dhw:bdwrt5677 -r44100 -p1024 -n2
```

Another example `~/.jackdrc`. Note with `-P`, which is the flag for playback only.  In qjackctl, this is the `Audio` setting, usually set to duplex.  For this USB audio device (which has no capture functionality), JACK throws errors and refuses to run in duplex mode.
```
/usr/bin/jackd -dalsa -dhw:Audio -r48000 -p1024 -n2 -P
```

Test with `mplayer -ao music.mp3`. Change volume settings via `alsamixer`. If it works, you are good!





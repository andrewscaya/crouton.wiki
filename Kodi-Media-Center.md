from [kodi.tv](kodi.tv)
>Kodi (formerly XBMC) is a free and open source media player application developed by the XBMC/Kodi Foundation, a non-profit technology consortium. Kodi is available for multiple operating-systems and hardware platforms, featuring a 10-foot user interface for use with televisions and remote controls. It allows users to play and view most videos, music, podcasts, and other digital media files from local and network storage media and the internet.

# This target is under development and exists in the kodi branch.  Development is 90% complete, and is mostly awaiting testing.

Kodi is a target that can be installed with `-t kodi`.

### Features/Notes:
- Works best with modern Ubuntu (~16.04)
- can play h.264 & h.265 out of the box (tested with Acer C720 peppy & Toshiba Chromebook 2 swanky)
- smb/samba works out of the box. cannot scan, must enter port with hostname (445).
- volume is separate from ChromeOS. (make sure it's turned up in chromeos)
- DOES NOT work with kiwi/extension

## My personal recommendation
I recommend making separate from other targets. `sudo sh ~/Downloads/crouton -t kodi -n kodi`

## Tested With: (feel free to add your model)
- Acer C720 (peppy)
- Toshiba Chromebook 2 (swanky)

## TODO
- Fluff out info regarding Kodi uses
- Detail power management tweaks (once completed)
- Detail recommended settings
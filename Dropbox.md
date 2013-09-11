This won't work
===

After getting Dropbox to compile and run, it complains that it's missing the proprietary daemon, which is impossible to download anywhere. So this is a dead end for now. Vote at https://www.dropbox.com/votebox/358/linux-arm-support

In case the daemon is released
===

This is a work in progress to help compile dropbox by source

`sudo apt-get install libnautilus-extension-dev python-gtk2 python-docutils`

Download the source and follow instructions at https://www.dropbox.com/install2

`./configure; make`

`sudo make install`

`./dropbox start -i`

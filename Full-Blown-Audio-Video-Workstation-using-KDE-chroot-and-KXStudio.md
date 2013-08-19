This may surprise you as much as it surprised me... Special thanks goes to David Schneider (dnschneid) who started crouton and to drinkcat at the crouton issues list for finding out some important details concerning turning off the Chrome Audio System (cras) so you don't inadvertently make strangeness happen by accidentally playing sounds in Chrome OS. Note: Not all of this will work with a Samsung ARM processor ... yet! But JACK audio seems to work if you turn off the Chrome Audio System (cras) with `sudo initctl stop cras` as described below.

I have a fully working installation of KDE KXStudio running on a 3-pound, $199 Chromebook! This is the Intel-inside Acer C7 currently at Walmart and other locations for $199 - making it - when working in conjunction with a crouton linux KDE chroot and KXStudio installed from the Ubuntu:Upgrade page - the least expensive full-blown audio workstation in the world!

First, take your Chromebook and place it into Developer mode (Do so at your own risk, etc.). This model does it from software rather than a hardware switch like some other models. You press the escape key, F4 (reload) key and power button at the same time to reboot into a special mode, then press CTRL-D when the "Broken Chrome OS" screen comes up and wait a moment. Press Enter from the page that appears to be led into the creation of the Developer mode. When it re-boots, you'll be at a "scary face" page -- just hit CTRL-D to get past it and connect to your Wifi and create your login. If you've synced all your settings with other machines, all of your settings will come back after about 5 minutes. But... we're after a linux installation next! Watch a video of this all being done here: http://youtu.be/vpDtD4eKBB4?t=4m4s -- except we're installing KDE rather than XFCE since KXStudio runs best with that.

This version of linux - crouton - actually runs a desktop installation over the top of the existing Chrome OS linux (yes, Chrome OS is a linux desktop with drivers built into its custom kernel). First, go download it to your Downloads folder here:

http://goo.gl/fd3zc

and read the ReadMe page and the Wiki page:

https://github.com/dnschneid/crouton/blob/master/README.md

https://github.com/dnschneid/crouton/wiki

Now hit [b]CTRL-ALT-T[/b] to enter crosh and type in `shell` and hit enter to get to the command line.

Install a 12.04 KDE desktop using this command next:

`sudo sh -e ~/Downloads/crouton -t chrome,kde -n kxstudio -r precise`

It takes about 10-15 minutes on a fast connection.

Enter your new KDE installation now by typing:

`sudo startkde`

Now go to the http://kxstudio.sourceforge.net/Documentation:Ubuntu:Upgrade]KXStudio:Ubuntu:Upgrade page and run all the commands there in your terminal. You may need to install synaptic to get the ppa command to work (I did):

`sudo apt-get install synaptic`

Do install the KDE4 ppa as well. (in the instructions page)

After everything is installed, log-out and it will bring you back to the Chrome OS.

Type in this at your crosh shell prompt to turn off the Chrome OS system audio:

`sudo initctl stop cras`

It will return:

`cras stop/waiting`

Now enter your KXStudio installation with:

`sudo startkde`

Navigate to the KXStudio Welcome Page in System a little ways down and force the settings to be updated, and go ahead and apply the KXStudio theme.

Now log-out and `sudo startkde` again and you'll be in KXStudio!

BTW - you can return to the Chrome OS with the key combo CTRL-ALT-Backarrow(F2) (or on some machines, CTRL-ALT-SHIFT-Backarrow(F2)) and return to KXStudio with CTRL-ALT-SHIFT-Forwardarrow(F3). So, you get a full Linux with your Filezilla and KXStudio and Skype and your Cloud Machine Chrome OS all running so you can switch between the two in a flash!

JACK worked from Cadence after manually starting it (auto-start does not seem to work), but I had to go into the ALSA mixer to turn on my headphones at one point (they muted themselves) - You might want to add the Speakers volume control also, but probably not necessary.

**We probably cannot (yet) make KXStudio work on an ARM based Chromebook, like a Samsung - you'll have to install your own QJacktl and other audio utilities as KXStudio's PPA's are written for x86/64 machines... but then you'll need to _definitely_ shut off cras to avoid a bad restart-causing crash coming about from trying to run the two sound systems at the same time.**

Here are notes from the conversation I had with drinkcat at the crouton issues thread: https://github.com/dnschneid/crouton/issues/318

> In KXStudio using Cadence to control Jackd, the JACK server starts fine and
> I can get playback from VLC set to output to JACK if I have the Alsa Bridge
> Type setting to:

> (None) "No Bridge in Use"
> OR
> ALSA ->PulseAudio->Jack(Plugin)
> OR
> ALSA->Jack(Plugin)

> The ALSA->Loop->JACK setting does not work - that is, it attempts to start
> but then fails without an error message. I do not know if I'll need it, as
> VLC allows direct connection to JACK from its Audio preferences.

> Happiness with VLC, then! It can play directly into JACK with the ALSA
> bridge set to None. When I stop the Jack server, the audio stops as well.
> Start Jack and I can re-start playback with VLC.

> Even with JACK stopped Rhythmbox plays as normal. Rhythmbox seems to play
> through ALSA, so it does not care whether JACK is started or not (but
> manually stopping a running JACK server will crash Rhythmbox... that stops
> the audio, but is unrecoverable and requires a terminate command).

> The final test is with Ardour.

> Yay! Ardour works! We've got a mean audio machine here now! This is pretty
> amazing!

> I think my problem earlier was actually not with the CRAS server, however.

> I just did a test without trying to stop cras and all ran just fine (on an
> Acer Chromebook C7 - the 99 Walmart edition running Intel). What you have
> discovered possibly applies only to the Samsung ARM processor based
> machines.  (But perhaps it is still quite important to not have to audio
> systems running at the same time... crashes or no crashes.)

> I think it was my confusion over the ALSA->Loop->JACK setting not working
> that may have been causing my lack of sound - that is, you'd hit Start and
> the startup would fail. I did not at that juncture attempt other settings
> (like None) because I always had used the ALSA->Loop->JACK setting.

> When I run
> `sudo initctl stop cras`
> I get the message
> `cras stop/waiting`
> That is in the shell before running
> the KXStudio kde chroot.
> Then I typed
> `sudo initctl start cras`
> and got
> [code]cras start/running, process 26026[/code]
> -- so I suppose that tells me what process to kill if I want to stop it
> that way. But, like I said, even without stopping cras, JACK is running and
> I can hear AND record audio from VLC and Ardour. (My internal mic was on by
> default, so I could see it in the meters in Ardor and hear it in the
> headphones when I bumped it! Whoops! Watch those inputs!) :-)

> It probably is a good idea to stop cras while using the audio in KXStudio, but I'm not certain I am accomplishing this or not. Does cras stop/waiting indicate success?

 drinkcat commented:

> I believe the output you get means it worked. You can always verify if cras is running with something like 

> `ps -eaf | grep cras`

> And yes, I would stop cras before starting JACK. It may not be fully necessary, but strange things may happen if you try to play sounds in Chrome OS (even inadvertently).


Run that last command drinkcat mentioned in the crosh shell before starting up KDE/KXStudio - it was worthless running it in KXStudio's terminal (to me at least!)

I've upgraded this Chromebook to 64 gigs of SSD drive space and added another 2 GB of RAM -  instructions here: http://youtu.be/s0gNi4sNLiQ?t=11m23s - but that's because I'm crazy and just wanted a 3-pound killer writing machine originally that is now a killer audio/video laptop to play with! The stock system will work, but don't fill up Ardour with too many tracks on the stock machine!

People will not BELIEVE you are doing this on a Chromebook, my friends! :-)

Terry

(Page adapted from a post at the LinuxMusicians.com KXStudio forum: http://linuxmusicians.com/viewtopic.php?f=47&t=11394 )
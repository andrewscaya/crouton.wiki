# Ubuntu

## End of Life releases

crouton nominally doesn't support EOL releases of distros, but feel free to file a bug and we'll try to fix things that break.

 - `quantal` (12.10) reached EOL on 18 April 2014.
 - `raring` (13.04) reached EOL on 27 January 2014.
 - `saucy` (13.10) reached EOL on 17 July 2014.
 - `utopic` (14.10) reached EOL on 23 July 2015.
 - `vivid` (15.04) reached EOL on 04 February 2016.

See [Ubuntu wiki](https://wiki.ubuntu.com/Releases) for a full list.

## Upgrade instructions  [Be wary with this process--many users experience terminal issues with X following the upgrade]

To upgrade to a more recent version of Ubuntu, you can use [Ubuntu's update manager](http://www.ubuntu.com/download/desktop/upgrade), or follow these instructions in a crosh shell:
* `sudo enter-chroot -n <chroot_name>` (replace `<chroot_name>` by the name of your chroot, e.g. `raring`)
* `sudo apt-get install update-manager-core python-apt`
* `sudo do-release-upgrade`

After the upgrade, it is important to make sure that crouton is updated:
* `sudo sh -e ~/Downloads/crouton -n <chroot_name> -u`

By default, the name of a chroot is its release name (e.g. a `raring` chroot's name is `raring`). After an upgrade, you end up with a `saucy` chroot, whose name is `raring`. Confusing? You can easily rename it with:
* `sudo edit-chroot -m saucy raring`

### Upgrade from LTS to non-LTS

LTS releases (e.g. `precise`, 12.04) are supported by Ubuntu for 5 years. By default, they will not upgrade to non-LTS release (e.g. `quantal` 12.10). If you really want to do that, edit `/etc/update-manager/release-upgrades` and replace `Prompt=lts` by `Prompt=normal`.

# Debian

Following the Debian guide and updating the chroot should work. (untested)
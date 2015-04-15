## Becoming root
By default the BlackBox+Ekiga image will log you in as the user 'box' but in order to edit the files on the image you will need to be root (see [root-acces] [1]). There are several ways to do this:
* Use the 'Root Terminal' option from the menu
* Open LXTerminal and become root with the command `sudo -s`
* Become root only for specific actions, for example `sudo leafpad /etc/asterisk/extensions.conf`
The later option is the safest and by far the most common practice but the first two alternatives are easier.

## Editing files
If you are using the command line, `mcedit` is a nice simple editor. For example to edit `/etc/asterisk/extensions.conf` 

```sh
  mcedit /etc/asterisk/extensions.conf
```

When working from the graphical environment provided on the Blackbox+Ekiga virtual image there is a graphical editor called `leafpad`. Working with mcedit in a terminal works also fine.

## Managing files
To manage files around you may use all the Unix commands (`ls`, `mv`, `rm`, ...) or use the tool `mc` which provides a convenient dual-panel interface to manage all the content of system

## Sharing file with the host operating system
Virtualbox let you share files with the host system, for instance the Windows system you installed VirtualBox on. To share a directory you can use the configuration option in the settings of your image.
![Sharing folders](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/shared.png)

Check out the folder Virtualbox then mounted for you in the Linux image with the command `mount`. There should be a line that reads something like `none on /media/sf_tmp-host type vboxsf (rw,nodev,relatime)`. This means the shared folder is available at `/media/sf_tmp-host`

If it is not mounted automatically you can mount it manually as root:

```sh
  mkdir -f /tmp/shared
  mount -t vboxfs <directory> /tmp/shared
```

just replace `<directory>` by the name of your shared folder.    
    

## Restarting a service

This can be done via `invoke-rc.d` or by directly using the matching service script:

    invoke-rc.d <service> restart
    /etc/init.d/<service> restart 

## Bringing a network interface up and down
    ip link set dev <interface> up
    ip link set dev <interface> down


[1]:http://www.linfo.org/root.html
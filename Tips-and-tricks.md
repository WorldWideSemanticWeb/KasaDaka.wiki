## Editing files
If you are using the command line, `mcedit` is a nice simple editor. For example to edit `/etc/asterisk/extensions.conf` 

first get [root-acces] [1] to the file by typing 
```sh
  $sudo -s 
```
then 
```sh
    mcedit /etc/asterisk/extensions.conf
```
When working from the graphical environment provided on the Blackbox+Ekiga virtual image there is a graphical editor called `gedit`. Working with mcedit in a terminal works also fine.

## Managing files
To manage files around you may use all the Unix commands (`ls`, `mv`, `rm`, ...) or use the tool `mc` which provides a convenient dual-panel interface to manage all the content of system

## Restarting a service

This can be done via `invoke-rc.d` or by directly using the matching service script:

    invoke-rc.d <service> restart
    /etc/init.d/<service> restart 

## Bringing a network interface up and down
    ip link set dev <interface> up
    ip link set dev <interface> down


[1]:http://www.linfo.org/root.html
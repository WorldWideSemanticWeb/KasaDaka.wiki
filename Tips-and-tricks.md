## Editing files
If you are using the command line, `mcedit` is a nice simple editor. For example to edit `/etc/asterisk/extensions.conf` type 

    mcedit /etc/asterisk/extensions.conf

When working from the graphical environment provided on the Blackbox+Ekiga virtual image there is a graphical editor called `gedit`. Working with mcedit in a terminal works also fine.

## Restarting a service
This can be done via `invoke-rc.d` or by directly using the matching service script:

    invoke-rc.d <service> restart
    /etc/init.d/<service> restart 

## Bringing a network interface up and down
    ip link set dev <interface> up
    ip link set dev <interface> down

## I can not call the VirtualBox image
If your SIP phone works but you can not connect to the blackbox it is probably because of the way the networked in configured in the virtualbox. Try to switch from the default "NAT" setting to the "Bridge" mode, restart the network in the blackbox and try again.

![Example of configuration for the bridge mode](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/bridge.png)


## Ekiga fails with a message "Security Check failed"
Try to see if your user has access to the hardware. On ubuntu systems you need to add yourself to the group "voice", some other distributions use the group "audio" for the same goals. To add the user "foo" to the group "voice" do

    usermod foo -a -G voice 

## Asterisk does not react to calls
Two things likely to happen, either asterisk is not running at all or it is running but could not read the configuration files. First ensure it is correctly running by restarting the service and check the status

    invoke-rc.d asterisk restart
    invoke-rc.d asterisk status

If it still does not work verify that all the configuration and sound files are owned by asterisk

    ls -lR /etc/asterisk
    ls -l /var/lib/asterisk/sound/custom

all the files should belong to "asterisk asterisk" (user group) and not "root root". To change the owner execute the following as root

    chown asterisk:asterisk /etc/asterisk -R
    chown asterisk:asterisk /var/lib/asterisk


# Asterisk does not react to calls
Two things likely to happen, either asterisk is not running at all or it is running but could not read the configuration files. First ensure it is correctly running by restarting the service and check the status

    invoke-rc.d asterisk restart
    invoke-rc.d asterisk status

If it still does not work verify that all the configuration and sound files are owned by asterisk

    ls -lR /etc/asterisk
    ls -l /var/lib/asterisk/sound/custom

all the files should belong to "asterisk asterisk" (user group) and not "root root". To change the owner execute the following as root

    chown asterisk:asterisk /etc/asterisk -R
    chown asterisk:asterisk /var/lib/asterisk


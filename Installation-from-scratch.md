This page lists what to do for setting up a Blackbox from scratch

# Install the channel for the dongle

```sh
apt-get install autodev
apt-get install asterisk-dev
```
Compile
```sh
autoconf
automake -a
DESTDIR="/usr/lib/asterisk/modules" ./configure
make
```
Switch to root to install the module and the configuration file, then restart asterisk
```sh
make install
cp etc/dongle.conf /etc/asterisk/
chown asterisk:asterisk /etc/asterisk/dongle.conf
invoke-rc.d asterisk restart
```
Test that everything is fine
```sh
asterisk -rx 'dongle show devices'
```


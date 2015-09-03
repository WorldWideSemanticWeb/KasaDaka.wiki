The Kasadaka is made a set of software connected to each other. Some of them are optional and can be installed only when some specific services need them. This guide assumes that you have a working Raspbian setup and lists the things to do to install the Kasadaka softwares on it.

### Web browser (Chromium)
Services that require a Web (touch) interface will require a Web browser. Currently Chrome is the only one offering support for the HTML5 speech extensions. We install it with apt-get:

    sudo apt-get install chromium

### Phone interface (Asterisk + extension)
We first install Asterisk:
```sh
sudo apt-get install asterisk
```

The installation of the dongle extension require a number of additional things we will remove after it is completed:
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


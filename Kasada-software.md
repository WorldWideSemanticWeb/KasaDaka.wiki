The Kasadaka is made a set of software connected to each other. Some of them are optional and can be installed only when some specific services need them. This guide assumes that you have a working Raspbian setup and lists the things to do to install the Kasadaka softwares on it.

### General configuration
Tweak the bash profile of root:
```sh
sudo -s
cd /root
rm .bashrc
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/root/.bashrc
exit
```


### Phone interface (Asterisk + extension)

#### Install Asterisk
We first install Asterisk:
```sh
sudo apt-get install asterisk
```

#### Configure Asterisk
We will now clean a bit the directory with the configuration files to focus on the only ones we really use. These configuration files we need activate the micro-HTTP server we will need for some services, the AMI interface that is used for Web-based services that need to interact with Asterisk, and other default configuration files.
```sh
sudo -s
cd /etc/asterisk
yes|rm *
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/asterisk.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/extensions.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/http.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/logger.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/manager.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/modules.conf
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/sip.conf
cd manager.d
wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/etc/asterisk/manager.d/admin.conf
cd ..
chown asterisk:asterisk * -R
exit
```

We also add a music file with sound of the country side around '-Hertogenbosch posted by [klankbeeld on FreeSounds](http://www.freesound.org/people/klankbeeld/sounds/269490/) because this file is used by the default extensions.conf we just copied.
```sh
cd /var/lib/asterisk/sounds
sudo mkdir custom
sudo chown asterisk:asterisk custom
cd custom
sudo wget https://github.com/WorldWideSemanticWeb/KasaDaka/raw/master/var/lib/asterisk/sounds/custom/nature.sln
sudo chown asterisk:asterisk nature.sln
```

We also add an example on how to send an SMS via an Web-based service.
```sh
cd /var/lib/asterisk/
sudo mkdir static-http
sudo chown asterisk:asterisk static-http
cd static-http
sudo wget https://raw.githubusercontent.com/WorldWideSemanticWeb/KasaDaka/master/var/lib/asterisk/static-http/example-send-sms.html
sudo chown asterisk:asterisk example-send-sms.html
```

#### Install the dongle extension
The installation of the dongle extension require a number of additional things we will remove after it is completed:
```sh
sudo apt-get install build-essential automake autoconf asterisk-dev
```
We compile and install the dongle extension as well as its configuration file
```sh
cd /tmp
wget https://github.com/bg111/asterisk-chan-dongle/archive/master.zip
unzip master.zip
cd asterisk-chan-dongle-master
autoconf
automake -a
DESTDIR="/usr/lib/asterisk/modules" ./configure
make
sudo make install
sudo cp etc/dongle.conf /etc/asterisk/
sudo chown asterisk:asterisk /etc/asterisk/dongle.conf
sudo invoke-rc.d asterisk restart
```
That's it ! We can now do a bit of clean-up
```sh
cd ..
sudo apt-get remove build-essential automake autoconf asterisk-dev
rm master.zip
rm -rf asterisk-chan-dongle-master
```

The following command should list the dongle if everything works fine (and the dongle is plugged in !)
```sh
asterisk -rx 'dongle show devices'
```

### Web browser (Chromium)
#### Install the browser
Services that require a Web (touch) interface will require a Web browser. Currently Chrome is the only one offering support for the HTML5 speech extensions. We install it with apt-get:

    sudo apt-get install chromium

We then need to make the RPi boot directly into the graphical mode with the Web browser open to the local server.

#### Boot to Web view
We now need to configure the Kasadaka in order to boot directly to a web interface pointing to http://localhost/index.html . To do this we first install "rungetty"
```sh
sudo apt-get install rungetty
```
We create a user "kasadaka" and deactivate the password for it.
```sh
sudo adduser kasadaka
sudo passwd -d kasadaka
```
Then, in /etc/inittab replace
```sh
1:2345:respawn:/sbin/getty 38400 tty1
```
by
```sh
1:2345:respawn:/sbin/rungetty tty1 --autologin kasadaka 
```

Documentation used:
  * http://ubuntuforums.org/showthread.php?t=31310&page=2
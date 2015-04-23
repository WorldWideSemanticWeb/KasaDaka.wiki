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
Install as root
```sh
make install
```


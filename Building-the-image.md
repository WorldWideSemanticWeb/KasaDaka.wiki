This page documents the creation of a custom KasaDaka image which contains all the packages needed to start a Kasadaka with a minimal pre-set configuration. There are several ways to create such a custom image. We currently boot into the latest official Raspbian image, adjust the content and re-pack the image. For more convenience this process is ran on a desktop PC via Qemu instead of being ran on the RPi itself.

# Boot up Raspbian
It is necessary to download a Linux kernel for the RPi and the image. 
* Kernel: https://github.com/dhruvvyas90/qemu-rpi-kernel
* Image: https://www.raspberrypi.org/downloads/raspbian/

Once the files are in place, start first by converting the .img into the image format of Qemu :

    qemu-img convert -f raw -O qcow2 2015-05-05-raspbian-wheezy.img kasadaka.qcow

Then launch Qemu with bash as init:

    qemu-system-arm -cpu arm1176 -m 256 -M versatilepb -kernel kernel-qemu \
    -no-reboot -serial stdio -hda kasadaka.qcow \
    -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw init=/bin/bash" 

We will now tweak a bit the image to make it properly work. Start by opening "/etc/ld.so.preload" to comment with a # the single line there is in it. To edit the file, do 

    nano -w /etc/ld.so.preload

Then we need to map the device names to the one the RPi expects. To do that edit a new udev rules file:

    nano -w /etc/udev/rules.d/90-qemu.rules 

and place the following content in it:

    KERNEL=="sda", SYMLINK+="mmcblk0"
    KERNEL=="sda?", SYMLINK+="mmcblk0p%n"
    KERNEL=="sda2", SYMLINK+="root"

Finally execute "sync" to be sure all the changes are persisted to disk and press Ctrl+D to shutdown the machine. Now that the image should be ready for a proper run we boot it again without using bash

    qemu-system-arm -cpu arm1176 -m 256 -M versatilepb -kernel kernel-qemu \
    -no-reboot -serial stdio -hda kasadaka.qcow \
    -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw" 

# Setup the system
## Basic configuration
Open the configuration tool raspi-config:

    sudo raspi-config

In "8 Advanced Options" enable the SSH deamon. Then close the tool and reboot.

## Update and remove some packages
We first update everything:

    sudo apt-get update
    sudo apt-get dist-upgrade

And then remove packages we won't need:

    sudo apt-get remove lxde python3 python3-minimal 
    sudo apt-get remove libgtk-3-common libgtk2.0-common
    sudo apt-get autoremove

## Install the packages for the Kasadaka
The Kasadaka is made a set of software connected to each other. Some of them are optional and can be installed only when some specific services need them.

### Web browser (Chromium)
Services that require a Web (touch) interface will require a Web browser. Currently Chrome is the only one offering support for the HTML5 speech extensions. We install it with apt-get:

    sudo apt-get install chromium

### Phone interface (Asterisk + extension)


# Re-package the image
We need to first remove the specific modifications made for running in Qemu. Start with a "nano -w /etc/ld.so.preload" to re-enable the listing of libraries. Then suppress the file "/etc/udev/rules.d/90-qemu.rules". Finally convert the image back into a raw format:

    qemu-img convert -f qcow2 -O raw kasadaka.qcow kasadaka.img


# Sources
The following documentation is inspired from
* https://gist.github.com/stefanozanella/4608873
* http://www.cnx-software.com/2012/07/31/84-mb-minimal-raspbian-armhf-image-for-raspberry-pi/
* http://www.unixmen.com/emulating-raspbian-using-qemu/
* https://gist.github.com/stefanozanella/4608873
* Very detailed guide about running Raspbian on Windows: http://www.pcsteps.com/1199-raspberry-pi-emulation-for-windows-qemu/ 

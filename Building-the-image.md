This page documents the creation of a custom KasaDaka image which contains all the packages needed to start a Kasadaka with a minimal pre-set configuration. There are several ways to create such a custom image. We currently boot into the latest official Raspbian image, adjust the content and re-pack the image. For more convenience this process is ran on a desktop PC via Qemu instead of being ran on the RPi itself.

# Boot up Raspbian
It is necessary to download a Linux kernel for the RPi and the image. 
* Kernel: https://github.com/dhruvvyas90/qemu-rpi-kernel
* Image: https://www.raspberrypi.org/downloads/raspbian/

Once the files are in place, start first by converting the .img into something that can be changed:

    qemu-img convert -f raw -O qcow2 2015-05-05-raspbian-wheezy.img kasadaka.qcow

Then launch Qemu:

    qemu-system-arm -kernel kernel-qemu -cpu arm1176 -m 256 -M versatilepb -no-reboot -serial stdio -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw init=/bin/bash" -hda kasadaka.qcow


# Sources
The following documentation is inspired from https://gist.github.com/stefanozanella/4608873 , http://www.cnx-software.com/2012/07/31/84-mb-minimal-raspbian-armhf-image-for-raspberry-pi/ , http://www.unixmen.com/emulating-raspbian-using-qemu/
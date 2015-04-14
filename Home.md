# Get it up and running
The first thing to do is to install [VirtualBox](https://www.virtualbox.org/) on your system. Then you have the choice of either using the minimal blackbox and a SIP phone on your host computer, or use a blackbox image with a pre-installed client. The former is the closest to the actual setup on the small hardware but the later will probably be easier to use. If you are unsure, go for the pre-installed SIP phone.

In both images the password for root is "blackbox". There is also a normal user named "box" which has the password "box". Besides Ekiga, there is no difference in terms of software installed.

## Blackbox and external client
### Installation
Then, download the [virtual image of the BlackBox](https://surfdrive.surf.nl/files/public.php?service=files&t=a05848388610db84b172a9e4cf056546) and import it (menu "File -> Import Appliance"). Once the machine is imported, start it to get it running
![The BlackBox running](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/blackbox.png)



### Testing
The BlackBox is by default configured with a SIP interface and a little menu. In order to test it you first need to have a SIP phone installed on your computer. Two popular choices are [LinPhone](http://www.linphone.org/) and [Ekiga](http://www.ekiga.org/). Install one of these and configure it properly. Once this is done you will be able to call SIP numbers such as `sip:500@ekiga.net` or `sip:zakim@voip.w3.org`.

Once your SIP phone is correctly configured you can call the blackbox. Its IP is normally shown on the header message. If there is nothing there log on into the BlackBox and display your IP address using the command `ip addr`:
![Getting the IP of the virtual machine](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/showip.png)

In this screenshot the IP is `192.168.0.22`. Use your SIP phone to call to `sip:testing@192.168.0.22` and you will be hearing the [sound of the country side around '-Hertogenbosch](http://www.freesound.org/people/klankbeeld/sounds/269490/) :-) While you are enjoying it, you can press 1 to switch to hearing a beep and 2 to terminate the call. You can also just wait until the end of the sound file.

## Blackbox with integrated client
Download an install the [image of the blackbox with Ekiga](https://surfdrive.surf.nl/files/public.php?service=files&t=4c944edd9b82064106aad07533c69360) and import it (menu "File -> Import Appliance"). Once the machine is imported, start it to get it running

![The BlackBox with Ekiga running](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/blackbox_ekiga.png)

The orange icon on the bottom left part of the screen is Ekiga. Click on it to open the phone and then call the contact "BlackBox" to call the blackbox. To press numbers click on the "Dialpad" tab.

![Ekiga running](https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/img/ekiga.png)


# Hack it
There are several things you can do starting from this

## Change the phone menu 
The software taking care of answering the phone is called "Asterisk". All the relevant configuration files are in `/etc/asterisk`. If you want to change the menu you have to play around with the file `extensions.conf` in that directory. Don't forget to reload the dialplan after every modification ! You do it this way:
    
    asterisk -rx 'dialplan reload'

## Create new sound files
To add more sound files and, for instance, record&play a personal prompt the best is to record the message with the software of your choice, or find an existing file, and convert this to the `sln` format used by Asterisk. [Sox](http://sox.sourceforge.net/) is available on the BlackBox and can take care of almost any kind of input. Here is how to use it to convert a file `input.flac` into `test.sln`:

    sox input.flac -r 8k -t raw -e signed-integer -b 16 -c 1 nature.sln

Once your file is ready place it under `/var/lib/asterisk/sounds/custom` and change its owner to `asterisk:asterisk`:
  
    mv nature.sln /var/lib/asterisk/sounds/custom
    chown asterisk:asterisk /var/lib/asterisk/sounds/custom





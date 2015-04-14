This page is about modifying what happens when you call Asterisk

# Asterisk language for menu

(to be completed)

# Creating your own content

## Change the phone menu 
The software taking care of answering the phone is called "Asterisk". All the relevant configuration files are in `/etc/asterisk`. If you want to change the menu you have to play around with the file `extensions.conf` in that directory. Don't forget to reload the dialplan after every modification ! You do it this way:
    
    asterisk -rx 'dialplan reload'

## Create new sound files
To add more sound files and, for instance, record&play a personal prompt the best is to record the message with the software of your choice, or find an existing file, and convert this to the `sln` format used by Asterisk. [Sox](http://sox.sourceforge.net/) is available on the BlackBox and can take care of almost any kind of input. Here is how to use it to convert a file `input.flac` into `test.sln`:

    sox input.flac -r 8k -t raw -e signed-integer -b 16 -c 1 nature.sln

Once your file is ready place it under `/var/lib/asterisk/sounds/custom` and change its owner to `asterisk:asterisk`:
  
    mv nature.sln /var/lib/asterisk/sounds/custom
    chown asterisk:asterisk /var/lib/asterisk/sounds/custom

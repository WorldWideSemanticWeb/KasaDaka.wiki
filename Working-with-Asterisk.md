This page is about modifying what happens when you call Asterisk. All the necessary configuration files are in `/etc/asterisk`

# Asterisk dialplan

You will find it in `/etc/asterisk`. It's the file called `extensions.conf`

## Default dialplan

This is the default dialplan that is playing the nature sounds and waiting for input is available there: https://raw.githubusercontent.com/WorldWideSemanticWeb/BlackBox/master/etc/asterisk/extensions.conf

It is made of sections containing lines starting with `exten =>`. Let's look at `[default]` which is the section Asterisk will use whenever someone calls :

    [default]
    exten => _.,1,Goto(menu,s,1)

The first part of what follows `exten =>` is a pattern that has to match a caller or sequence number. The string `_.` means "match anything". This way you may phone to the blackbox with `sip:testing@<IP>` and replace `testing` by anything you like. The digit that follows is the  sequence number, the one indicate that this exten action will be the first thing to do when finding a matching caller. The last bit is the action to take. `Goto(menu,s,1)` means jump to the section `menu` at the first line starting with `exten => s,1`.

The section `menu` starts with a header 

    [menu]

There is then a first command which just rings back for 2 seconds. This can be useful to re-ensure the user that something is about to happen

    exten => s,1,Ringing

Asterisk then answers the call. You can notice than here instead of using the sequence number 2 it says `n` for "next". This is easier than using the number and having to change all of them if a new command need to be inserted somewhere

    exten => s,n,Answer

We then play the background music. This command does not block the processing and Asterisk will directly move to the next one. If you wish to stop the script until the music is played use command `Play` instead.

    exten => s,n,Background(/var/lib/asterisk/sounds/custom/nature)

Asterisk will now wait for the caller to press something

    exten => s,n,WaitExten

If the button pressed was 1 (notice the `s` has been replaced by `1`) we go to the submenu

    exten => 1,1,Goto(submenu,s,1)

If the user pressed 2 we just hangup

    exten => 2,1,Hangup

The default part of the dialplan called `submenu` just plays a beep sound and hangup
    
    [submenu]
    exten => s,1,Playback(beep)
    exten => s,n,Hangup

## More information
* The content of the dial plan is explained on the [Wiki of Asterisk](https://wiki.asterisk.org/wiki/display/AST/Contexts%2C+Extensions%2C+and+Priorities)
* To learn more about the `_.`, `s` and other things you can use as the first element of the extension commands to to [the documentation about pattern matching](https://wiki.asterisk.org/wiki/display/AST/Pattern+Matching)

# Creating your own content

## Record the caller
The following submenu code will record the caller for 10 seconds and then play the recorded file back
 
    [submenu]
    exten => s,1,Playback(beep)
    exten => s,n,Record(/tmp/asterisk-recording-${CALLERID(name)}-${CALLERID(num)}.sln,2,10,q)
    exten => s,n,Playback(/tmp/asterisk-recording-${CALLERID(name)}-${CALLERID(num)})
    exten => s,n,Hangup

## Change the phone menu 
The software taking care of answering the phone is called "Asterisk". All the relevant configuration files are in `/etc/asterisk`. If you want to change the menu you have to play around with the file `extensions.conf` in that directory. Don't forget to reload the dialplan after every modification ! You do it this way:
    
    asterisk -rx 'dialplan reload'

## Create new sound files
To add more sound files and, for instance, record&play a personal prompt the best is to record the message with the software of your choice, or find an existing file, and convert this to the `sln` format used by Asterisk. [Sox](http://sox.sourceforge.net/) is available on the BlackBox and can take care of almost any kind of input. Here is how to use it to convert a file `input.flac` into `test.sln`:

    sox input.flac -r 8k -t raw -e signed-integer -b 16 -c 1 nature.sln

To convert an entire directory you can do something like

```sh
mkdir -p output
for file in `ls *.wav`; do
	out=${file/wav/sln}
	sox $file -r 8k -t raw -e signed-integer -b 16 -c 1 output/$out
done
```

Once your file is ready place it under `/var/lib/asterisk/sounds/custom` and change its owner to `asterisk:asterisk`:
  
    mv nature.sln /var/lib/asterisk/sounds/custom
    chown asterisk:asterisk /var/lib/asterisk/sounds/custom

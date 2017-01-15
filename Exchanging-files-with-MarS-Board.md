Sometimes you want to upload a file form the build host to the Mars Board or download a file.

There are several choices

## Using a USB Stick

trivial, eh.

## Using a network connection

Many images contain a ssh daemon which allows secure file exchange via a network connection by using the `scp` command. E.g. to upload a file `my_module.ko` from the build host to the home folder of user root on a MarS Board with IP address 123.456.78.90 use

<pre>
scp my_module.ko root@123.456.78.90:/home/root
</pre>

## Using the serial connection

This is not as comfortable as a network connection.

### Upload a file `my_module.ko` to the MarS Board

Prerequiisites:
* a serial connection from the build host using `minicom -D /dev/ttyUSB0 -w`
* the `lrz` program is installed on MarS Board. It comes with the `lrzsz` recipe and should already be in your image.

On the MarS board (in the root command shell prompt) enter   

<pre>
lrz
</pre>

`lrz` will now listen for incoming data and the shell will not accept new commands while lzr is running!

<pre>
root@marsboard:~# lrz
�z waiting to receive.**B0100000023be50
</pre>


On the build host in minicom press `Ctrl+A S` ("Send file"). 
A menu appears where you can choose a protocol. `zmodem` is the default, that's okay, press Enter.
An ASCII file dialog appears. Navigate to the file to be uploaded. When you have selected the file, press enter and the file is transferred to the board.
Navigation is somewhat akward. to select a file, press SPACE, to change the current directory press SPACE *twice*. (A good kept secret from my grandfather). For details, see [man minicom](http://linux.die.net/man/1/minicom).

<pre>
root@marsboard:~# lrz                                                          
�**B0100000023be50ive.**B0100000023be50                                       
                                                                               
         +-----------[zmodem upload - Press CTRL-C to quit]------------+       
         |Sending: my_module.ko                                        |       
         |Bytes Sent:    384   BPS:187                                 |       
         |Sending:                                                     |       
         |Ymodem sectors/kbytes sent:   0/ 0k                          |       
         |Transfer complete                                            |       
         |                                                             |       
         | READY: press any key to continue...                         |       
         +-------------------------------------------------------------+       
                                                                               
                                                                               
                                                                               
                                                                               
                                                                               

                                                                               

CTRL-A Z for help | 115200 8N1 | NOR | Minicom 2.7 | VT102 | Offline | ttyUSB0 
</pre>

When finished, the file is on the board.

Note: this does **not overwrite** existing files, watch out for a "sz: skipped:" message!

### Downloading 
 
On the board, use `lsz filename`

# Alternatives

You may instead try [[editing files on the target]].
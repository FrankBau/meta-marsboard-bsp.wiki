## Autologin after boot

in file /etc/inittab, comment out a line and insert the line below:

    #1:12345:respawn:/sbin/getty 38400 tty1                      
    1:2345:respawn:/bin/login -f root tty1 </dev/tty1 >/dev/tty1 2>&1

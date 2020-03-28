# My Mididings script is _also_ a frontend to MPG123

This procedure works for my RPI with Ubuntu Mate 16.04

Download MPG123 latest version 
[https://sourceforge.net/projects/mpg123/files/mpg123/](https://sourceforge.net/projects/mpg123/files/mpg123/)

**Procedure**
1. Extract source code to a directory
1. sudo ./configure --with-cpu=generic_fpu
1. sudo make
1. sudo make install

I had an error with automake (version too old)

* To fix I had to run that command : 
**sudo autoreconf** and restart the procedure at step #2
***

I had to update the symlinks in /usr/lib/arm-linux-gnueabihf
* lrwxrwxrwx 1 root root 35 mar 22 12:20 libmpg123.so.0 -> /usr/local/lib/libmpg123.so.0.44.10
* lrwxrwxrwx 1 root root 33 mar 22 12:30 libout123.so.0 -> /usr/local/lib/libout123.so.0.2.2

**Procedure**
1. cd /usr/lib/arm-linux-gnueabihf
1. sudo ln -sf /usr/local/lib/libmpg123.so.0.44.10 libmpg123.so.0
1. sudo ln -sf /usr/local/lib/libout123.so.0.2.2 libout123.so.0

***


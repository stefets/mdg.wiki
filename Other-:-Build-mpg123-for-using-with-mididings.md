# My Mididings script is _also_ a frontend to MPG123

**Automatic procedure** 

run /src/scripts/update_mpg123.sh available in the current repository

**Manual procedure**

Download MPG123 latest version 
[https://sourceforge.net/projects/mpg123/files/mpg123/](https://sourceforge.net/projects/mpg123/files/mpg123/)

1. Extract source code to a directory
1. sudo ./configure --with-cpu=generic_fpu
1. sudo make
1. sudo make install

I had an error with automake (version too old)

* To fix I had to run that command : 
**sudo autoreconf** and restart the procedure at step #2
***
I had to create the symlinks in /usr/lib/arm-linux-gnueabihf

        (build) root@rpi3:/usr/local/bin# ldd mpg123
        linux-vdso.so.1 (0x7efea000)
        /usr/lib/arm-linux-gnueabihf/libarmmem-${PLATFORM}.so => /usr/lib/arm-linux-gnueabihf/libarmmem-v7l.so (0x76f51000)
        libmpg123.so.0 => not found
        libout123.so.0 => not found
        libsyn123.so.0 => not found
        libm.so.6 => /lib/arm-linux-gnueabihf/libm.so.6 (0x76ecf000)
        libc.so.6 => /lib/arm-linux-gnueabihf/libc.so.6 (0x76d81000)
        /lib/ld-linux-armhf.so.3 (0x76f66000)

**Procedure**
1. cd /usr/lib/arm-linux-gnueabihf

`sudo ln -sf /usr/local/lib/libmpg123.so.0 libmpg123.so.0`

`sudo ln -sf /usr/local/lib/libout123.so.0 libout123.so.0`

`sudo ln -sf /usr/local/lib/libsyn123.so.0 libsyn123.so.0`


**Result**
1. lrwxrwxrwx  1 root root       29 Jun  1 22:00 libout123.so.0 -> /usr/local/lib/libout123.so.0
1. lrwxrwxrwx  1 root root       29 Jun  1 22:01 libmpg123.so.0 -> /usr/local/lib/libmpg123.so.0
1. lrwxrwxrwx  1 root root       29 Jun  1 22:02 libsyn123.so.0 -> /usr/local/lib/libsyn123.so.0


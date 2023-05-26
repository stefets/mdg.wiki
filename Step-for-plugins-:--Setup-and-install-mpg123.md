# My Mididings script is _also_ a frontend to MPG123

Download MPG123 latest version 
[https://sourceforge.net/projects/mpg123/files/mpg123/](https://sourceforge.net/projects/mpg123/files/mpg123/)

1. Extract source code to a directory
1. sudo ./configure --with-cpu=generic_fpu
1. sudo make
1. sudo make install

If errors, fix symlinks

**Procedure**
1. cd /lib/x86_64-linux-gnu

`sudo ln -sf /usr/local/lib/libmpg123.so.0 libmpg123.so.0`

`sudo ln -sf /usr/local/lib/libout123.so.0 libout123.so.0`

`sudo ln -sf /usr/local/lib/libsyn123.so.0 libsyn123.so.0`


**Result**
1. lrwxrwxrwx  1 root root       29 Jun  1 22:00 libout123.so.0 -> /usr/local/lib/libout123.so.0
1. lrwxrwxrwx  1 root root       29 Jun  1 22:01 libmpg123.so.0 -> /usr/local/lib/libmpg123.so.0
1. lrwxrwxrwx  1 root root       29 Jun  1 22:02 libsyn123.so.0 -> /usr/local/lib/libsyn123.so.0


**I will not maintain this procedure in the future for the reason that I now use mididings with python3**

# Mididings
* Website http://das.nasophon.de/mididings/
* Source code https://github.com/dsacre/mididings
* Default installation : apt-get install mididings (Stable 20120419)
* Community : http://groups.google.com/group/mididings

# Dependencies
## Raspbian
* sudo apt-get install libboost-python1.50-dev
* sudo apt-get install libboost-thread1.50-dev

## Ubuntu
* sudo apt-get install libboost-python-dev
* sudo apt-get install libboost-thread-dev

## Raspbian and Ubuntu
* sudo pip install decorator
* sudo apt-get install libglib2.0-dev
* For the ALSA Backend
    * sudo apt install libasound2-dev
* For the JACK Backend
    * sudo apt install libjack-jackd2-dev

## Optionals 
* sudo pip install pyinotify for the AutoRestart() class in the hook() function

# Build
* ./setup.py build [--disable-jack-midi] [--disable-alsa-seq] [--enable-smf]
* ./setup.py install [--disable-jack-midi] [--disable-alsa-seq] 

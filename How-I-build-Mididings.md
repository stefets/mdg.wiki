# Mididings
* Website http://das.nasophon.de/mididings/
* Source code https://github.com/dsacre/mididings
* Default installation : apt-get install mididings (Stable 20120419)

# Dependencies
## Raspbian
* sudo apt-get install libboost1.50-all

## Ubuntu
* sudo apt-get install libboost-all-dev

## Raspbian and Ubuntu
* sudo pip install decorator
* sudo apt-get install libglib2.0-dev
* ALSA Backend
    * sudo apt install libasound2-dev
* JACK Backend
    * TODO

## Optionals 
* TODO

# Build
* ./setup.py build [--disable-jack-midi] [--disable-alsa-seq] [--enable-smf]
* ./setup.py install

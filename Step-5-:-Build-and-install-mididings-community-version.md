# Mididings information
* Official community fork https://github.com/mididings/mididings (REBORN 2023)
* Community group : https://groups.google.com/group/mididings
* (ABANDONNED) Website http://das.nasophon.de/mididings/
* (ABANDONNED)Official source code https://github.com/dsacre/mididings

## Prerequisite
* Python 3.11.3
* Boost 1.82 (see Wiki page on How I build Boost)
* The community fork : https://github.com/mididings/mididings

## Dependencies
* sudo apt-get install python3.11-venv
* sudo apt-get install libglib2.0-dev
* For the ALSA Backend
    * sudo apt install libasound2-dev
* For the JACK Backend
    * sudo apt install libjack-jackd2-dev

# Do the installation in a Python Virtual Environment
* pip install build
* pip install decorator
* pip install pyinotify
* pip install cython
* pip install wheel
* Install pyliblo, so clone the community fork : https://github.com/mididings/pyliblo for OSC and check my page on how I build this guy

# Installation
* Clone the community fork : https://github.com/mididings/mididings
* just build-wheel
* pip install dist/mididings*.whl


# This procedure is for Python 3.11

## Mididings information
* Website http://das.nasophon.de/mididings/
* Official source code https://github.com/dsacre/mididings (ABANDONNED)
* Official community fork https://github.com/mididings/mididings (REBORN 2023)
* Community group : https://groups.google.com/group/mididings

## Prerequisite
* Python 3.11
* Boost 1.81 (see How I build Boost)
* The community fork : https://github.com/mididings/mididings

## On Ubuntu
* sudo apt-get install python3.11-venv
* sudo apt-get install git 
* sudo apt-get install liblo-dev
* sudo apt-get install libglib2.0-dev
* For the ALSA Backend
    * sudo apt install libasound2-dev
* For the JACK Backend
    * sudo apt install libjack-jackd2-dev

# Create a Python 3.11 virtual environment and activate it
* pip install build
* pip install decorator
* pip install pyinotify
* pip install cython
* pip install wheel
* Clone the community fork : https://github.com/mididings/pyliblo for OSC

# Installation
* Clone the community fork : https://github.com/mididings/mididings
* make build
* pip install dist/mididings*.whl


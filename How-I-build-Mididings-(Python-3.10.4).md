# This procedure is for Python 3.10.4 on Raspbian Lite

## Mididings information
* Website http://das.nasophon.de/mididings/
* Official source code https://github.com/dsacre/mididings
* The not recommended default installation : apt-get install mididings (Stable 20120419)
* Community : https://groups.google.com/group/mididings

## Prerequisite
* Python 3.10.4
* Boost 1.78 (see How I build Boost 1.78)
* My fork : https://github.com/stefets/mididings/tree/build-2021-python3

## On Raspbian Lite
* sudo apt-get install python3-venv
* sudo apt-get install git
* sudo apt-get install liblo-dev
* sudo apt-get install libglib2.0-dev
* For the ALSA Backend
    * sudo apt install libasound2-dev
* For the JACK Backend
    * sudo apt install libjack-jackd2-dev

# Create a Python 3.10.4 virtual environment and activate it
* pip install decorator
* pip install pyinotify
* pip install cython
* pip install wheel
* pip install pyliblo

# Installation
* ./setup.py build
* ./setup.py install


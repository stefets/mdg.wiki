## **WORK IN PROGRESS TO MAKE MIDIDINGS RUN UNDER PYTHON3 VIRTUAL ENVIRONMENT**

# Mididings
* Website http://das.nasophon.de/mididings/
* Source code https://github.com/dsacre/mididings
* Default installation : apt-get install mididings (Stable 20120419)
* Community : http://groups.google.com/group/mididings
* My fork : https://github.com/stefets/mididings/tree/build-2021-python3

# On Raspbian Lite
* sudo apt-get install python3-venv
* sudo apt-get install git
* sudo apt-get install libboost-python-dev
* sudo apt-get install libboost-thread-dev
* sudo apt-get install liblo-dev
* sudo apt-get install libglib2.0-dev
* For the ALSA Backend
    * sudo apt install libasound2-dev
* For the JACK Backend
    * sudo apt install libjack-jackd2-dev

# In a Python3 Virtual Environment
* sudo pip install decorator
* sudo pip install pyinotify
* sudo pip install cython
* sudo pip install wheel
* sudo pip install pyliblo

# Installation
* ./setup.py build
* ./setup.py install


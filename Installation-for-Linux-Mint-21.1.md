## Dependencies
* Python 3.10
* apt-get install git
  * git clone the community fork : https://github.com/mididings/mididings
* apt-get install g++
* apt-get install python3.10-venv
* apt-get install libglib2.0-dev
* apt-get install libboost-dev
* apt-get install libboost-python-dev
* For the ALSA Backend
    * apt install libasound2-dev
* For the JACK Backend
    * apt install libjack-jackd2-dev
* apt-get install liblo for OSC and you will need the pyliblo community version, not the 0.10 version on pip

# Do the installation in a Python Virtual Environment
* Create and activate a virtual environment 
  * python3 -m venv path/to/venv/mididings_venv
  * Activate the environment 
    * source /path/to/venv/mididings_venv/bin/activate

* In the mididings directory where you have cloned the repo
  * pip install .

# Mididings information
* Official community fork 
  * https://github.com/mididings/mididings (Reborn in 2023)

* ABANDONNED 
  * Website http://das.nasophon.de/mididings/
  * Official source code https://github.com/dsacre/mididings

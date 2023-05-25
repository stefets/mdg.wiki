# To use OSC with mididings we need pyliblo
## Do the build in a Python 3.11 virtual environment
* sudo apt-get install liblo-dev
* git clone https://github.com/mididings/pyliblo.git
* pip install cython
* pip install wheel
* just build
* pip install dist/filename.whl
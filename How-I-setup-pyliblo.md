# To use OSC with mididings we need pyliblo
* sudo apt-get install liblo-dev
* git clone https://github.com/mididings/pyliblo.git
* pip install build
* python -m build --wheel
* pip install dist/*.whl

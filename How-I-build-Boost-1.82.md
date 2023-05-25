# Build Bootstrap to works with Python 3.11.3
* sudo apt install python3.11-dev
* Download Boost https://www.boost.org/users/history/version_1_82_0.html
* ./bootstrap.sh --prefix=/usr --with-python=python3.11 --with-libraries=python --with-libraries=thread
* ./b2 stage -j4 threading=multi link=shared
* sudo ./b2 install threading=multi link=shared
* In /lib
  * sudo ln -sf /lib/libboost_python311.so libboost_python.so
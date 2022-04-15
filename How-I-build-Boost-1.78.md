# Build Bootstrap to works with Python 3.10.4
* Download Boost https://www.boost.org/users/history/version_1_78_0.html
* ./bootstrap.sh --prefix=/usr --with-python=python3.10 --with-libraries=python --with-libraries=thread
* ./b2 stage -j4 threading=multi link=shared
* sudo ./b2 install threading=multi link=shared
* In /lib/arm-linux-gnueabihf/
  * sudo ln -sf /lib/libboost_python310.so libboost_python3.so
  * sudo ln -sf /lib/libboost_thread.so libboost_thread.so
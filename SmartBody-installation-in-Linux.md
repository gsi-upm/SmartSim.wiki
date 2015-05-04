To develop SmartSim, we have used the SDK that can be downloaded in the SmartBody page

[SDK Linux Download Link](http://sourceforge.net/projects/smartbody/files/SmartBody-r5924-linux.tar.gz/download)

With this link we will download a package that can be decompressed to a folder.

To build the SDK we will need the following packages

* cmake
* g++
* libxerces-c3-dev
* libgl1-mesa-dev
* libglu1-mesa-dev
* xutils-dev
* libxi-dev
* freeglut3-dev
* lib-glew-dev
* libxft-dev
* libapr1-dev
* libaprutil1
* libcppunit-dev
* liblapack-dev
* libblas-dev
* libf2c2-dev
* build-essential
* mono-devel
* mono-xbuild
* python-dev
* libopenal-dev
* libsndfile-dev
* libalut-dev
* libflkt1.3-dev
* libboost-all-dev
* libode-dev
* ncurses-dev
* libprotobuf-dev

To run the text-to-speech relay we need

* festival-dev
* ncurses-dev

To build the Ogre3D Viewer

* libzzip-dev
* libxaw7-dev
* libxxf86vm-dev
* libxrandr-dev
* libfreeimage-dev
* nvidia-cg-toolkit
* libois-dev
* libogre-dev
* ogre-1.8-samples-data

And for test suite

* imagemagick

We can install all this packages with apt-get from Linux repositories.

We will also need to download and install install the Boost numeric bindings

[Boost numeric bindings download link](http://mathema.ticia n.de/dl/software/boost-numeric-bindi ngs/boost-numeric-bindings-2008111 6.tar.gz)

We unpack the compressed file in /lib folder. We have to open the terminal in the generated folder and execute
* sudo mkdir /usr/local/include/boost
* sudo mkdir /usr/local/include/boost/numeric
* sudo cp -R boost/numeric/bindings /usr/include/boost/numeric

to install the boost numeric bindings.

We also need to install ActiveMQ. We unpack the compressed file in the SmartBody folder, we open the terminal in the generated folder and we execute

* ./configure --disable-ssl
* make
* sudo make install
* sudo ldconfig

When we have the packages installed, we need to perform the following actions to build SmartBody SDK


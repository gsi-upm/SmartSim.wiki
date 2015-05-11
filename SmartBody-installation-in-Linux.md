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
* libglew-dev
* libxft-dev
* libapr1-dev
* libaprutil1-dev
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
* libfltk1.3-dev
* libboost-all-dev
* libode-dev
* ncurses-dev
* libprotobuf-dev
* libprotoc-dev
* protobuf-compiler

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
* libogre-1.8-dev

And for test suite

* imagemagick

We can install all this packages with apt-get from Linux repositories.

We will also need to download and install install the Boost numeric bindings. To download it, we have to save the link of the version we need.

[Boost numeric bindings download link](http://mathema.tician.de/dl/software/boost-numeric-bindings/)

We unpack the compressed file in /lib folder (we must create the directory). We have to open the terminal in the generated folder and execute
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

In first place, we have to build speech tools and Festival. We open the terminal and execute the following instructions.

To build speech tools

* cd lib/festival/speech_tools
* chmod +x configure
* ./configure
* make clean
* make
* make install

To build festival

* cd /lib/festival
* chmod +x configure
* ./configure
* make clean
* make
* make install

If our version of libprotobuf is newer than 2.4.1, we have to regenerate the protoc files with the new version headers. To perform this action, we have to execute in a terminal.

* SMARTBODYPROTOCOLSPATH=/path/to/smartbody/src/protocols
* protoc -I=$SMARTBODYPROTOCOLSPATH --cpp_out=$SMARTBODYPROTOCOLSPATH sbmesh.proto
* protoc -I=$SMARTBODYPROTOCOLSPATH --cpp_out=$SMARTBODYPROTOCOLSPATH sbmotion.proto
* protoc -I=$SMARTBODYPROTOCOLSPATH --cpp_out=$SMARTBODYPROTOCOLSPATH sbutilities.proto

And, finally, we can build SmartBody using cmake

We create a build folder with mkdir and we build Smartbody in that folder. Opening the terminal in the SmartBody folder.

* mkdir buildfolder
* cd buildfolder
* cmake ..
* sudo make install

And SmartBody SDK will be built and installed
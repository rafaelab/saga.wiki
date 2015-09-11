### Requirements

To install SAGA the following packages are required
* [CRPropa 3](https://github.com/CRPropa/CRPropa3) or [GRPropa 1](https://github.com/rafaelab/GRPropa) (SAGA is meant to be used with these codes)
* [SQLite 3](http://www.sqlite.org/download.html) (version > 3.0; with r-tree option enabled)
* [Python](https://www.python.org/downloads/) (version 2.6 or 2.7)
* [SWIG](http://www.swig.org/) (version >= 2.0; required for python bindings)

### Downloading 

Clone the repository via git or [download it](https://github.com/rafaelab/saga/archive/master.zip) as a zip file. 

```
git clone https://github.com/rafaelab/saga.git
```

### Installing 

The installation of SAGA is done using CMake. You have to build an empty 'build' folder in SAGA's directory.

```
cd saga
mkdir build
cd build
```

Once in the build directory, you have to run cmake:

```
cmake .. 
make
make install
```
Other options to use during cmake, if needed:

* -DCMAKE_INSTALL_PREFIX=/home/user/installPrefix: where to install SAGA
* -DPYTHON_EXECUTABLE=pythonExecutable: name of python executable, in case it is not the standard one
* -DPYTHON_LIBRARIES=/home/user/python/lib/libpython2.7.so: should point to the python library, if not standard
* -DPYTHON_INCLUDE_PATH=/path/to/Python.h: path where Python.h is, in case python is not the system version


### Linking with CRPropa/GRPropa

The last step is to compile CRPropa with support to SAGA. To install CRPropa or GRPropa, read the instructions in the corresponding website [website](https://github.com/CRPropa/CRPropa3). If it is already installed, it should be recompiled to incorporate SAGA. When running cmake, just add the following flags: 
```
cmake -DSAGA_INCLUDE_DIR=/user/Softwares/saga/include -DSAGA_LIBRARY=/user/Softwares/saga/build/lib/libsaga.so
```
Note: Mac OS X users should replace libsaga.so by libsaga.dylib


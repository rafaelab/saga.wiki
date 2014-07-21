### Requirements

To install SAGA the following packages are required
* [CRPropa 3](https://github.com/CRPropa/CRPropa3)
* [SQLite 3](http://www.sqlite.org/download.html) (version > 3.0; with r-tree option enabled)
* [Python](https://www.python.org/downloads/) (version 2.6 or 2.7; optional but strongly recommended)
* [SWIG](http://www.swig.org/) (version >= 2.0; required for python bindings)
* [ROOT](http://root.cern.ch/drupal/content/downloading-root) (optional; useful for standalone usage of SAGA and for testing)


### Before Installing

First, it should be checked whether SQLite 3 was compiled with R-tree support. In most cases the SQLite3 version installed in the system does not support R-tree. To test if it is available just run:

```
sqlite3
sqlite> CREATE VIRTUAL TABLE testrtree USING rtree(id,minX,maxX,minY,maxY);
```


If an error message is returned then you need to compile SQLite3 with R-tree support. The procedure to install it is the standard 'configure', 'make', 'make install'. The configuration script should be run enabling multithreading and R-Tree:

```
./configure CFLAGS=-DSQLITE_ENABLE_RTREE=1 CFLAGS=-DSQLITE_ENABLE_RTREE=1 CFLAGS=-DSQLITE_THREADSAFE=2 [--prefix=/home/user/installPrefix]
make
make install
```

The option SQLITE_THREADSAFE=2 allows SQLite to access the same database with more than one thread.

Don't forget to add 

### Installing SAGA

The installation of SAGA is done using CMake. You have to build an empty 'build' folder in SAGA's directory.

```
cd SAGA-v1.0
mkdir build
cd build
```

Once in the build directory, you have to run cmake:

```
cmake ..  -DSQLITE3_INCLUDE_PATH=/path/to/sqlite3.h -DSQLITE3_LIBRARY=/home/user/sqliteInstallDir/lib/libsqlite3.so 
make
make install
```
Other options to use during cmake, if needed:

* -DCMAKE_INSTALL_PREFIX=/home/user/installPrefix: where to install SAGA
* -DPYTHON_EXECUTABLE=pythonExecutable: name of python executable, in case it is not the standard one
* -DPYTHON_LIBRARIES=/home/user/python/lib/libpython2.7.so: should point to the python library, if not standard
* -DPYTHON_INCLUDE_PATH=/path/to/Python.h: path where Python.h is, in case python is not the system version


### Linking with CRPropa

The last step is to compile CRPropa with support to SAGA. To install CRPropa take a look at the instructions in the [website](https://github.com/CRPropa/CRPropa3). If it is already installed, it should be recompiled to incorporate SAGA. When running cmake, just add the following flags: 
```
cmake -DSAGA_INCLUDE_DIR=/user/Softwares/saga/include -DSAGA_LIBRARY=/user/Softwares/saga/build/lib/libSAGA.so
```


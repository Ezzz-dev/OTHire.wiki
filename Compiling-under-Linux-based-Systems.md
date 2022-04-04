Follow this page: [Compiling on Debian 7 Wheezy](https://github.com/Ezzz-dev/OTHire/wiki/Compiling-on-Debian-7-Wheezy)

~~## Installing required packages~~

~~Needed packages:~~
* ~~git~~
* ~~cmake~~
* ~~gcc~~
* ~~boost library~~
* ~~lua library~~
* ~~gmp library~~
* ~~libxml2 library~~
* ~~luajit library (optional)~~

~~For instance, if you have Ubuntu or a Debian based distribution you can install all the required packages with these commands using apt-get:~~

```sh
sudo apt-get install build-essential cmake git-core
sudo apt-get install libboost-all-dev libgmp3-dev liblua5.1-dev libxml2-dev
```

## ~~Downloading the sources~~
```sh
git clone https://github.com/Ezzz-dev/OTHire
cd OTHire/source
```

## ~~Configuring~~

~~First create a build directory~~

```sh
mkdir build
cd build
```

### ~~Via CMake command line~~

~~If don't want to supply any option, just run:~~
```sh
cmake ..
```

~~Otherwise you can supply some available options like USE_LUAJIT, USE_MYSQL, USE_SQLITE, USE_CPP11, USE_PCH.
Example:~~
```sh
cmake .. -DUSE_LUAJIT=ON -DUSE_MYSQL=ON
```

~~If you do not have the libraries installed in the default locations, use `-DCMAKE_INCLUDE_PATH=` and `-DCMAKE_LIBRARY_PATH` to specify the search paths.~~

### ~~Via CMake graphical interface~~
~~You can use cmake-gui to configure before bulding, you will be able to change and check build options in the interface.~~

```sh
cmake-gui ..
```

## ~~Compiling~~

```sh
make
```

~~**TIP**: If you have multiple cores, use -j4 option to build using 4 cores.~~

## ~~Running~~
```sh
cd ..
./build/otserv
```
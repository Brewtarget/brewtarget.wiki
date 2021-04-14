# Introduction
  **Brewtarget** is built on top of many technologies. It is programmed in C++, uses [QT application framework](http://www.qt.io/) for building graphical interfaces, uses [SQLite](https://www.sqlite.org/) as its embeded DBMS. It also uses [CMake](http://www.cmake.org/) to generate cross-platform build targets.

# Building
## Prerequisite
### QT
In order to build an application using QT, you must use a version of QT which has been built specifically for your target platform. There are two ways you can do this, either to [download the right version](http://www.qt.io/download-open-source/) from QT's website, or to [[build the platform yourself|Building QT]].
### CMake
The build generator used in this project is CMake. It comes in two version: a GUI and a CLI. Both are installed by the same installer found here : [CMake installer](http://www.cmake.org/download/). If you use the CLI, make sure it is in your path : ```cmake --version```.
### SQLite CLI
This may only be required when using MinGW, but download [SQLite3 CLI](http://www.sqlite.org/2013/sqlite-shell-win32-x86-3071700.zip) and unzip the file somewhere in your path. I put it in the MinGW /bin directory.
## Configure
### CMake
**GUI**<br />
Run it, and point it to the directory where the brewtarget source code is located, and also give it a blank directory to put the generated files in. Press the configure button. If cmake does not find Qt, you'll have to manually tell it where Qt is located. Press the generate button to generate the project files.<br />
**CLI**
* Create a build directory
```
cmake
  -G "MinGW Makefiles"
  -DDO_RELEASE_BUILD={ON or OFF depending on your choice. OFF = default}
  -DCMAKE_PREFIX_PATH={Path to QT's build of your toolchain and target. ex: D:/Programs/qt/5.4/mingw491_32}
  {path to brewtarget repository}
```

### SQLite CLI
This may only be required when using MinGW, but download [SQLite3 CLI](http://www.sqlite.org/2013/sqlite-shell-win32-x86-3071700.zip) and unzip the file somewhere in your path. I put it in the MinGW /bin directory.
## Build
Open the project files and run the targets. The `package` target will generate a .exe NSIS installer.

# Using MSYS2

There is an option to use a collection of tools and libraries [MSYS2](https://www.msys2.org/). It provides easy setup off all required tools for building Brewtarget in a way close as in Linux systems.
After installing MSYS2 as in instruction should install some additional components. In MSYS2 terminal copy next:

`
pacman -S mingw-w64-i686-cmake mingw-w64-i686-make mingw-w64-i686-gcc mingw-w64-i686-qt5 mingw-w64-i686-xalan-c mingw-w64-i686-nsis
`

Add to environment variable PATH path to MinGW bin in MSYS2, for example: C:\msys64\mingw32\bin;C:\msys64\mingw32\i686-w64-mingw32\bin

So, it's all you need to build project. 
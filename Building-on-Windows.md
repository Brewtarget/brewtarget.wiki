# Introduction
  **Brewtarget** is built on top of many technologies. It is programmed in C++, uses [QT application framework](http://www.qt.io/) for building graphical interfaces, uses [SQLite](https://www.sqlite.org/) as its embeded DBMS. It also uses [CMake](http://www.cmake.org/) to generate cross-platform build targets.

## Building with QT
  In order to build an application using QT, you must use a version of QT which has been built specifically for your target platform. There are two ways you can do this, either to [download the right version](http://www.qt.io/download-open-source/) from QT's website, or to [[build the platform yourself|Building QT]].

#SQLite CLI
This may only be required when using MinGW, but download [SQLite3 CLI](http://www.sqlite.org/2013/sqlite-shell-win32-x86-3071700.zip) and unzip the file somewhere in your path. I put it in the MinGW /bin directory.

# Cmake
Download the [cmake gui](http://www.cmake.org/cmake/resources/software.html) and install. Run it, and point it to the directory where the brewtarget source code is located, and also give it a blank directory to put the generated files in. Press the configure button. If cmake does not find Qt, you'll have to manually tell it where Qt is located. Press the generate button to generate the project files.

# Compile Brewtarget
Open the project files and run the targets. The `package` target will generate a .exe NSIS installer.
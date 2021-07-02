# Getting Started

To develop on brewtarget, you will need to install [cmake](http://www.cmake.org), git, Xerces-C++, Xalan-C++, Doxygen and the qt development libraries.  On Debian systems like Ubuntu, this is a question of installing the following packages (with sudo apt install or similar):

* cmake (>= 2.8.11)
* git
* libxerces-c-dev
* libxerces-c-doc
* libxalan-c-dev
* libxalan-c-doc
* libboost-all-dev
* doxygen
* qt5-default
* qtbase5-dev
* qttools5-dev
* qttools5-dev-tools
* qtmultimedia5-dev
* libqt5webkit5-dev
* libqt5sql5-sqlite
* libqt5sql5-psql
* libqt5svg5
* libqt5svg5-dev
* libqt5multimedia5-plugins

You will also need a compiler for which cmake can generate project files or makefiles, such as g++ or clang++.

After using git to clone your brewtarget repository into `~/brewtarget/`,

    $ cd ~
    $ mkdir build
    $ cd build
    $ cmake ../brewtarget
    $ make

## Mac

On mac, you need to install [Xcode](https://developer.apple.com/xcode/), [cmake](http://www.cmake.org), [git](http://git-scm.com/download/mac), sqlite3 (should already be installed), and Qt 4.8 (both the [standard libraries](http://download.qt-project.org/official_releases/qt/4.8/4.8.5/qt-mac-opensource-4.8.5.dmg) and [debug libraries](http://download.qt-project.org/official_releases/qt/4.8/4.8.5/qt-mac-opensource-4.8.5-debug-libs.dmg) ). Xcode 4.2.1 seems to work for OSX 10.7.2.

Download and install all of these packages except Qt. Follow the instructions below when installing Qt.

### Installing Qt 4.8

Be sure to **completely** install Xcode first. The Xcode "installer" just installs an icon in the Applications directory to *really* install Xcode. If you install Qt before completing the Xcode installation, all the Qt stuff will get moved from `/Developer` to `/Developer-old`. If you do not heed this instruction, you will find that `cmake` gives you an error like:

    Could NOT find Qt4 (missing: QT_MOC_EXECUTAbLE QT_RCC_EXECUTABLE
    QT_UIC_EXECUTABLE) (found suitable version "4.8.5", minimum required is
    "4.6.0")

If it goes to `/Developer-old` by accident, you can copy all the Qt folders into the appropriate `/Developer` directory, for example: `/Developer-old/Applications/Qt` -> `/Developer/Applications/Qt`. Or, you can just brute force it:

    $ cp -a -n /Developer-old/* /Developer/
    $ rm -rf /Developer-old

## Development Environment

This is a [cmake](http://www.cmake.org) project, whose project files CMakeLists.txt are present in each source directory. As such, all you need for a good development environment is a good text editor (kate, gedit, notepad++, vim, etc.) and a command line to run cmake (or optionally one of the cmake GUIs). Qt Creator _can_ read the CMakeLists.txt as a project file, but we _highly_ discourage using Qt Creator to create new files to add to the project, because it edits the CMakeLists.txt file in very strange ways. If you must use it, use it only to modify existing files.

You **will** need Qt Designer for editing the .ui files that describe each GUI element in the project.

## Next...

[Using git](https://github.com/Brewtarget/brewtarget/wiki/Collaborating)
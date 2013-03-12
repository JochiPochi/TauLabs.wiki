_**This is a work in progress. If you see anything wrong or have extra info, please fix or add it.**_

This page describes the procedures for setting up a Windows machine to compile _TauLabs_ firmware and GCS software. This setup is based on the [OpenPilot Windows setup](http://wiki.openpilot.org/display/Doc/Windows%3A+Building+and+Packaging).

## Download Required Programs ##

Git - http://git-scm.com/downloads

Python 2.7.3 - http://www.python.org/download/releases/2.7.3/

Qt 4.8.1 or higher but not 5.0 - http://qt-project.org/downloads

Qt Creator - http://qt-project.org/downloads

GNU Tools for ARM Embedded Processors 4.7+ - https://launchpad.net/gcc-arm-embedded/+download

MinGW - http://sourceforge.net/projects/mingw/files/

SDL - http://www.libsdl.org/release/SDL-devel-1.2.15-mingw32.tar.gz

## Install Required Programs ##

The following has been validated as providing a working build environment on Windows Server 2008 R2 when using the default paths that the installers provide.

1. Install msysgit. You will use this to clone the TauLabs repository to your machine. It also provides a bash shell.
2. Install Python 2.7.3. Python is used when building firmware.
3. Install the ARM Toolchain. The ARM cross compiler used to build firmware.
4. Install Qt 4.8.4 or a Qt SDK. Qt provides much of the GUI framework behind GCS. If you install the SDK then some MinGW tools are provided.
5. Install MinGW base, start a cmd.exe window and use ``mingw-get mingw32-make`` to fetch the MinGW make package. MinGW provides the make utility and interprets the Makefile and build system.
5. Unpack SDL into either the MinGW directories or the [QT SDK]\mingw directories (see note below)

The OpenPilot Wiki states: Unpack SDL to a temporary folder <SDL> and copy the following libraries into the appropriate directories:

	xcopy /s /e <SDL>\bin\SDL.dll   C:\Qt\2010.05\mingw\bin\SDL.dll
	xcopy /s /e <SDL>\include\SDL\* C:\Qt\2010.05\mingw\include\SDL
	xcopy /s /e <SDL>\lib\*         C:\Qt\2010.05\mingw\lib

## Setup to build

Clone the repository to your computer.

After downloading the code from the repo you need to copy a few files from the code into Git’s install directory.

	<top>\make\winx86\bin\* (all files)  to  C:\Program Files\Git\bin
	<top>\make\winx86\cmd\* (all files)  to  C:\Program Files\Git\cmd

Edit the copied file **C:\Program Files\Git\cmd\sh.cmd** to ensure the paths to the installed tools are correct.

To enter the build environment, you should be able to type "sh" (without quotes) into command prompt.

## Misc Notes ##

* make sure the TauLabs repo doesn't reside in a deep path, the ARM tool chain appears to have a problem with long path names... C:\TauLabs works
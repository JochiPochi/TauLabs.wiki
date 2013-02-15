_**This is a work in progress. If you see anything wrong or have extra info, please fix or add it.**_

This page describes the procedures for setting up a Windows machine to compile _TauLabs_ firmware and GCS software. This setup is based on the [OpenPilot Windows setup](http://wiki.openpilot.org/display/Doc/Windows%3A+Building+and+Packaging).

## Download Required Programs ##

Git - http://git-scm.com/downloads

Python 2.7.3 - http://www.python.org/download/releases/2.7.3/

Qt 4.8.1 or higher but not 5.0 - http://qt-project.org/downloads

Qt Creator - http://qt-project.org/downloads

Arm Toolchain - https://launchpad.net/gcc-arm-embedded/+download

MinGW - http://sourceforge.net/projects/mingw/files/

SDL - http://www.libsdl.org/release/SDL-devel-1.2.15-mingw32.tar.gz

## Install Required Programs ##

Install all the downloaded programs.

Unpack SDL into the appropriate directories, the following is from OpenPilot:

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
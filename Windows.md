_**This is a work in progress. If you see anything wrong or have extra info, please to fix or add it.**_

This page describes the procedures for setting up a Windows machine to compile _PhoenixPilot_ firmware and GCS software. This setup is based on the [OpenPilot Windows setup](http://wiki.openpilot.org/display/Doc/Windows%3A+Building+and+Packaging).

## Download Required Programs ##

Download these programs.

Git - http://git-scm.com/downloads

Python 2.7.3 - http://www.python.org/download/releases/2.7.3/

Qt SDK 4.8 or higher but not 5.0 - http://www.developer.nokia.com/info/sw.nokia.com/id/da8df288-e615-443d-be5c-00c8a72435f8/Qt_SDK.html

Arm Toolchain - https://launchpad.net/gcc-arm-embedded/+download

SDL (not sure if needed) - http://www.libsdl.org/release/SDL-devel-1.2.15-mingw32.tar.gz

## Install Required Programs ##

Install all the downloaded programs.

## Setup to build

Clone the repository to your computer.

After downloading the code from the repo you need to copy a few files from the code into Git’s install directory.

	<top>\make\winx86\bin\* (all files)  to  C:\Program Files\Git\bin
	<top>\make\winx86\cmd\* (all files)  to  C:\Program Files\Git\cmd

Edit the copied file **C:\Program Files\Git\cmd\sh.cmd** to ensure the paths to the installed tools are correct.

To enter the build environment, you should be able to type "sh" (without quotes) into command prompt.
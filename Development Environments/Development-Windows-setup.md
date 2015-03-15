_**This is a work in progress. If you see anything wrong or have extra info, please fix or add it.**_

This page describes the procedures for setting up a Windows machine to compile _TauLabs_ firmware and GCS software. This setup is based on the [OpenPilot Windows setup](http://wiki.openpilot.org/display/Doc/Windows%3A+Building+and+Packaging).

## Download Required Programs ##

Git - http://git-scm.com/downloads

Python 2.7.3 - http://www.python.org/download/releases/2.7.3/

Qt 4.8.1 - http://jenkins.taulabs.org/distfiles/

NOTE: to build NEXT you need Qt >= 5.0.1. (http://qt-project.org/downloads - use version with MinGW included)

Qt Creator - http://qt-project.org/downloads (is a part of Qt install usually)

GNU Tools for ARM Embedded Processors 4.7+ - https://launchpad.net/gcc-arm-embedded/+download

MinGW - (packaged with QtSDK)

DD - http://www.chrysocome.net/downloads/dd-0.6beta3.zip

JDK - http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

Win32 OpenSSL - http://slproweb.com/products/Win32OpenSSL.html

## Install Required Programs ##

The following has been validated as providing a working build environment on Windows Server 2008 R2 when using the default paths that the installers provide.

1. Install msysgit. You will use this to clone the TauLabs repository to your machine. It also provides a bash shell.
2. Install Python 2.7.3. Python is used when building firmware.
3. Install the ARM Toolchain. The ARM cross compiler used to build firmware.
4. Install Qt SDK. Qt provides much of the GUI framework behind GCS. If you install the SDK then some MinGW tools are provided.
5. Copy DD.EXE from your DD-xxx.ZIP to your git bin folder ("c:\Program Files (x86)\Git\bin\dd.exe")
6. Install JDK if you want to compile AndroidGCS
7. Install Win32OpenSSL. Copy libeay32.dll and ssleay32.dll from the installed /bin directory to TauLabs/tools/win32openssl. You will have to make the /tools/win32openssl directory.

## Setup to build

Clone the repository to your computer.

After downloading the code from the repo you need to copy a few files from the code into Git’s install directory.

	<top>\make\winx86\bin\* (all files)  to  C:\Program Files\Git\bin
	<top>\make\winx86\cmd\* (all files)  to  C:\Program Files\Git\cmd

Edit the copied file **C:\Program Files\Git\cmd\sh.cmd** to ensure the paths to the installed tools are correct.  (e.g. https://gist.github.com/peabody124/5695814 )


To enter the build environment, launch cmd.exe and type"sh" (without quotes) into command prompt.

## Misc Notes ##

* make sure the TauLabs repo doesn't reside in a deep path, the ARM tool chain appears to have a problem with long path names... C:\TauLabs works



-------------------------------

# WIP notes from peabody124

1. Download and install [[Git|http://git-scm.com/downloads]]. Once installed, you must add this to your environmental variables PATH. Add to the "Variable value:" field C:\Program Files (x86)\Git\cmd" if that matches where you installed it.
1. Download [[this file|http://wiki.taulabs.org/files/windows-sh.cmd]] and save it as sh.cmd in C:\Program Files (x86)\Git\cmd
1. Download and install [[Python 2.7.3| http://www.python.org/download/releases/2.7.3]] to c:\Python27
1. Launch cmd.exe and type "sh"

At this point you should have a command shell and go to c:\ and enter `git clone git@github.com:TauLabs/TauLabs.git` to get a copy of the repository. 


-------------------------------
#notes from jys0305
1. Install NSIS Unicode，not NSIS，if you want make gcs installer.otherwise when you make package,you will get an error like this:Invalid command: 锘?  !include: error in script: ".\translations\languages.nsh" on line 1
Error in script .                                                                                                  
2. close Anti-virus software,if you get error like permission denied

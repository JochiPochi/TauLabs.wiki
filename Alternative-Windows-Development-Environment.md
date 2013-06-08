The current and supported TauLabs development environment for Windows is found on the [[Windows]] page. If you deviate from those instructions the development environment probably won't work and you are on your own.

### Motivation
This page is a collection of notes on the development environment for Windows that tries to explain how the components interact so that "unsupported" development environments can be built. It is intended to help people that are trying to configure their system to build Taulabs when they have conflicts with how the supported environment works.

The supported environment requires specific versions of tools installed to specific locations. Some attempt has been made to allow tools to be accessible via the system path, however the system is quite sensitive and it is very easy to cause problems resulting in a broken development environment. 

### Requirements
* a Bash shell
* Git
* Qt Library 4.8.x
* MinGW toolchain (Qt compatible)
* Python 2.7

### Other Useful Tools
* [[Console2|http://sourceforge.net/projects/console/]] - a GUI console wrapper

### MinGW
MinGW is the C and C++ compiler used to build the GCS and the UAV Object Generator. MinGW's port of GNU make (mingw32-make.exe) is used on Windows to process the main Makefile which includes building firmware for the various flight controller boards.

The current Taulabs is written using the Qt 4.8 SDK. Note that the Qt 4.8 Library packages distributed by Qt are built against GCC 4.4 and require a MinGW compiler toolchain that is binary compatible with GCC 4.4. It is not possible to use the MinGW compilers that are packaged as part of the Qt 5.0 SDK distribution as they are built with newer GCC (4.6+) compilers.

To build Taulabs against Qt 4.8 you have essentially two options:
1. Install a binary distribution of Qt 4.8 and use a MinGW compiler toolchain that is binary compatible with GCC 4.4
2. Compile Qt 4.8 from source with your preferred version of the MinGW compiler toolchain

There is a Qt 4.8 compatible [[MinGW binary package provided by Qt|http://builds.qt-project.org/job/mingw32-windows/]] however at the time of writing it appears the latest successful build is several months old.

There is a page at the Qt Project that describes how [[MinGW is supported|http://qt-project.org/wiki/MinGW]].


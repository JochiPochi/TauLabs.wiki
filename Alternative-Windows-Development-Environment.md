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
# TauLabs Wiki

## Targets that run Tau Labs

This is a partial list of targets(flight controller) that run the Tau Labs software stack.

* [[Flying F3|Creating-a-FlyingF3-from-scratch]] - cheap (<15$) commercially available STM32F3 based platform system.  Typically requires a shield to break out the connectors or some manual wiring. Capable of RTH and PH.
* [Quanton](http://www.quantec-networks.de/quanton/) - powerful STM32F4 based platform with large amounts of connectivity including 8 PWM in and 8 PWM out, and four serial ports.  Fully navigation capable.
* [[Sparky]] - small single sided STM32F3 DIY platform. Capable or RTH and PH.
* [Copter Control](http://www.openpilot.org/products/openpilot-coptercontrol-platform/) - Older STM32F1 based platform.  Legacy support and not recommended for new designs.
* [[FlyingF4|Creating a FlyingF4 from scratch]] - STM32F4 based discovery board but needs a shield to provide sensors.
* RevoMini - OpenPilot STM32F4 based board.  Not available.

## Getting started

The best place to start is to ask either on irc (freenode.net #taulabs) or on the [forums](http://forums.taulabs.org).  Stable software (called master) can be found here: http://jenkins.taulabs.org/artifacts/master/ and is the best version to start with.

A brief guide for getting started flying can be found [[here|Configuring-your-new-board-for-basic-flight]].

For instructions on using the Android GCS please see the [[Android Users Guide]].

To follow the cutting edge development here are the builds from next.  Do not use these unless you know what you are doing.
* [Next builds](http://jenkins.taulabs.org/artifacts/)

## Developer Documentation ##
* [[Development-virtual-machine]]
* [[Firmware Architecture|Firmware-Architecture-Overview]]
* [[Contributing]]
* [[Setting up a Development Environment|Development-Environments]]
* [[Build and Debug GCS using Qt Creator|Build and Debug GCS using Qt Creator]]
* [[Creating a bug report]]
* [Doxygen Documentation for Flight Code](http://taulabs.org/TauLabs/doxygen/flight/html/index.html)
* [[Compiling OSG|osg]]
* [[PH Testing]]
* [[Ublox GPS Configuration for Tau Labs FC]]

####Note: 
This wiki uses Markdown. Unfortunately Gollum (the front end) does not currently provide a WYSIWYG editor so one needs to read this format: http://daringfireball.net/projects/markdown/syntax 
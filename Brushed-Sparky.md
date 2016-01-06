Brushed Sparky is a different form factor for [Sparky2](https://github.com/TauLabs/TauLabs/wiki/Sparky2) that adds brushed motor drivers on the outputs so it can directly drive the motors. The arms are also motor mounts which makes it a nice compact FPV solution. It uses the same firmware file (fw_sparky2.tlfw) as sparky2.

For development history and additional information see [this](http://buildandcrash.blogspot.com/2015/03/brushedsparky-v02.html) and [this](http://buildandcrash.blogspot.com/2015/02/brushedsparky-sparky2-microquads.html) blog posts.

<img src="images/brushedsparky.png" height=400 />

**Note**: Version 0.2 and 0.3 has a footprint for a TX5823 5.8 ghz VTX module that uses Boscam E frequencies. Make sure your receiver hardware is compatible with this.

[Click here to see an assembly and configuration video](https://vimeo.com/126726640).

# Assembly
1. Install the motor mounts by pressing them through from the bottom and then crushing the pins with needle nosed pliers.
1. Install the motors with red and blue wires in the front left and back right motor mounts by pushing them firmly from below. Repeat with the white and black leads in the front right and back left positions. If a motor feels loose, then apply some electrical tape.
1. Put CW props in the front left and back right motors. CCW props in the front right and back left. Do not push too firmly on the motor shaft or you can pop the back off.
1. Install the landing gear covers on each arm, being careful to run the wire through the bottom gap.
1. Solder your 5.8ghz cloverleaf antenna to the 3 pin "VTX ANT" header in the middle. The center pin is the signal position.
1. Your video camera header is a JST-SH connector when looking at the board from above is "Audio, Video, 5V, 0V" from left to right. Solder a cable to your camera, keeping the cable length short. Plug in the camera and secure it with some strong double sided tape (e.g. 3M VHB tape).
1. Put a battery fastener on the bottom behind the RFM22B module. I like 3M Double Fastener tape for havign a nice firm connection.
1. Install an antenna for the RFM22B module if you are going to use it.
1. Solder power cable to the back, compatible with whichever batteries you use. Many of the 1S batteries are Walkera style connectors.

# Configuration
1. Download [Endomorphism-Bugfix](https://github.com/TauLabs/TauLabs/releases/tag/20151123) and use the firmware with [two small fixes for OpenLRS](https://raw.githubusercontent.com/wiki/TauLabs/TauLabs/files/fw_brushedsparky_endofix.tlfw)
1. Connect to GCS.
1. Import (File->Import Settings) [this](https://raw.githubusercontent.com/wiki/TauLabs/TauLabs/files/brushedsparky-20160106.uav) configuration file. Click save to flash.
1. Power cycle the board.
1. Import and save again.
1. Select your VTX channel in the hardware configuration page.
1. Select your receiver type (e.g. Spek sat, OpenLRS, or run the RFM22B Bind wizard -- Tools->RFM Bind Wizard).
1. Power cycle the board.
1. Run the input wizard to configure your transmitter.
1. Set your arming options and confirm the flight modes.
1. In the Attitude page run leveling and then save the settings.

At this point you should be good to fly.
Project Homepage: https://code.google.com/p/minimosd-extra/

1. Choose an SerialPort and select MavLinkTX
2. Open Object Browser and goto Settings/ModulesSettings/AdminState and enable UAVOMavlinkBridge
3. Setup you MinimOSD-Extra
   Have a look to the wiki: https://code.google.com/p/minimosd-extra/wiki/Configure 
4. To switch the screens with Accessory1 select channel 8
![Settings](https://f.cloud.github.com/assets/2094549/927104/b58354b8-ff99-11e2-87a9-8ef3e32326f9.jpg) 

### The mavlink channel numbers are linked to:

1. Throttle
2. Roll
3. Pitch
4. Yaw
5. FlightMode
6. Collective
7. Accessory0
8. Accessory1
9. Accessory2(not avail on mavlink)

### Support Mavlink Messages:

- #00 [HEARTBEAT](https://pixhawk.ethz.ch/mavlink/#HEARTBEAT)
- #01 [SYS_STATUS](https://pixhawk.ethz.ch/mavlink/#SYS_STATUS)
- #24 [GPS_RAW_INT](https://pixhawk.ethz.ch/mavlink/#GPS_RAW_INT)
- #30 [ATTITUDE](https://pixhawk.ethz.ch/mavlink/#ATTITUDE)
- #35 [RC_CHANNELS_RAW](https://pixhawk.ethz.ch/mavlink/#RC_CHANNELS_RAW)
- #49 [GPS_GLOBAL_ORIGIN](https://pixhawk.ethz.ch/mavlink/#GPS_GLOBAL_ORIGIN)
- #74 [VFR_HUD](https://pixhawk.ethz.ch/mavlink/#VFR_HUD)



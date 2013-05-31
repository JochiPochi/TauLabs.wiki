The current code does not have initialization strings to configure the GPS on each start-up. There are two ways to configure GPS for navigation. 

1. upload configuration file
The configuration file can be found.
[configuration file](https://groups.google.com/group/phoenixpilot/attach/a0176c9cdf10a138/quanton_gps_ubx_115K.txt?part=4&authuser=0)
The configuration file can be uploaded to GPS using U-Center and USB-RS232 converter.
According to PUG398
"you are welcome to try this ubx 115k file to see if it works. Just remember after writing it change baud to 115k in ucenter and write it **again**."

2. Manually enable in U-Center
First, disable all messages

Then, enable the following settings under Ublox 
POSLLH, NAVSOL, NAVDOP, VELNED, TIMEUTC, SVINFO

And also 
Update rate at 100 ms.  Mode to airborne <1g 



# Enabling ADC inputs

**Most boards CANNOT tolerate more than 3.3V brought into them. Make sure you are using an appropriate sensor for your board, such as [this one](https://www.sparkfun.com/products/9028)**

1. Enable the Battery module using the Modules - Enable page.
2. Configure the ADCRouting to indicate what the channels are. This is done by setting ADCRouting->ChannelMap[ADC#] to either Disabled, BatteryVoltage, BatteryCurrent, AnalogAirspeed or Generic. Make sure that you only try and use ADC# that are valid for the board you are using.
 **REBOOT**
Otherwise the following page is not enabled!

![Modules - Battery](http://www.klick-punkte.info/download/TauLabs/Modules_Battery.png)

3. If you are using the battery module, then make sure the values in FlightBatterySettings are appropriate for your battery type and sensor. 
4. Reboot the board.

*TODO: fill this out more*

Sensor          |Voltage Factor mV/Volt|Voltage Offset V|Current Factor mV/Amp|Current Offset
----------------|-------------|-------------|-------------|-------------
[AttoPilot 180A](https://www.sparkfun.com/products/10644)  | ?           |             | ?           |             
[AttoPilot 90A](https://www.sparkfun.com/products/9028)   |63.69        | -0,15       |36.60        | -0,6 A      
[RCTimer 90 A](http://www.rctimer.com/product_861.html)    |63.69        | -0,15       |36.60        | -0,6 A      

Optionally you can enable the MAVLinkRelay module to send this information to your OSD.
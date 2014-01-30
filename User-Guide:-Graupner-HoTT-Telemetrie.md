First you need a adapter because on Taulabs we have Rx/Tx but Graupner support only single wire serial.
![Graupner HoTT Telemetrie Adapter](http://www.klick-punkte.info/download/TauLabs/HoTT-Telemetrie_Adapter_1.png)

![Graupner HoTT Telemetrie Adapter](http://www.klick-punkte.info/download/TauLabs/HoTT-Telemetrie_Overview.png)

For using HoTT Telemetrie you have to enable one or more so called sensors:
![Graupner HoTT Telemetrie Adapter](http://www.klick-punkte.info/download/TauLabs/HoTT-Telemetrie_Sensor.png)

How the sensors work, you can read in the Graupner Manual:
* [Vario](http://www.klick-punkte.info/download/TauLabs/33601_VarioModul_WEB_V1.6_EN.pdf)
* [GPS](http://www.klick-punkte.info/download/TauLabs/33600_GPS_Module_WEB_V1.6_EN.pdf)
* [EAM](http://www.klick-punkte.info/download/TauLabs/33610_General_Engine_Module_WEB_V1.5_EN.pdf)
* [GAM](http://www.klick-punkte.info/download/TauLabs/33611_General_Air_Modul_WEB_V1.6_EN.pdf)
* [ESC](http://www.klick-punkte.info/download/TauLabs/Brushless_Control+T_EN.pdf)

Item              | Unit | EAM | GAM | ESC | GPS | Vario | Description
:--               | :--  |:--: |:--: |:--: |:--: |:--:   | :--
MinSpeed          | km/h |     |     |     | X   |       | Minimum speed in km/h
MaxSpeed          | km/h |     |     |     | X   |       | Maximum speed in km/h
NegDifference1    | m    |     | X   |     | X   | X     | Sink rate / Sec.
PosDifference1    | m    |     | X   |     | X   | X     | Climb rate / Sec.
NegDifference2    | m    |     | X   |     | X   | X     | Sink rate / 3 Sec.
PosDifference2    | m    |     | X   |     | X   | X     | Climb rate / 3 Sec.
MinHeight         | m    |     | X   |     | X   | X     | Minimum Altitude 
MaxHeight         | m    |     | X   |     | X   | X     | Maximum Altitude
MaxDistance       | m    |     |     |     | X   |       | Maximum distance in meter  
MinPowerVoltage   | V    | X   | X   |     |     |   
MaxPowerVoltage   | V    | X   | X   |     |     |   
MinSensor1Voltage | V    | X   | X   |     |     |   
MaxSensor1Voltage | V    | X   | X   |     |     |   
MinSensor2Voltage | V    | X   | X   |     |     |   
MaxSensor2Voltage | V    | X   | X   |     |     |   
MinCellVoltage    | V    | X   | X   |     |     |   
MaxCellVoltage    | V    | X   | X   |     |     |   
MaxCurrent        | A    | X   | X   |     |     |   
MaxUsedCapacity   | mAh  | X   | X   |     |     |   
MinSensor1Temp    | °C   |     | X   |     |     |   
MaxSensor1Temp    | °C   |     | X   |     |     |   
MinSensor2Temp    | °C   |     | X   |     |     |   
MaxSensor2Temp    | °C   |     | X   |     |     |   
MaxServoTemp      | °C   |     |     |     |     |   
MinRPM            | rpm  | X   | X   | X   |     |   
MaxRPM            | rpm  | X   | X   | X   |     |   
MinFuel           | ml   |     | X   |     |     |   
MaxServoDifference| ???  |     |     |     |     |   

![Graupner HoTT Telemetrie Adapter](http://www.klick-punkte.info/download/TauLabs/HoTT-Telemetrie_Warning.png)

Item              |  EAM | GAM | ESC | GPS | Vario | Description
:--               | :--: |:--: |:--: |:--: |:--:   | :--
[AltitudeBeep]|      |     |     | X   |       | 
[MinSpeed]
[MaxSpeed]
[NegDifference1]
[PosDifference1]
[NegDifference2]
[PosDifference2]
[MinHeight]
[MaxHeight]
[MaxDistance]
[MinPowerVoltage]
[MaxPowerVoltage]
[MinSensor1Voltage]
[MaxSensor1Voltage]
[MinSensor2Voltage]
[MaxSensor2Voltage]
[MinCellVoltage]
[MaxCurrent]
[MaxUsedCapacity]
[MinSensor1Temp]
[MaxSensor1Temp]
[MinSensor2Temp]
[MaxSensor2Temp]
[MaxServoTemp]
[MinRPM]
[MaxRPM]
[MinFuel]
[MaxServoDifference]
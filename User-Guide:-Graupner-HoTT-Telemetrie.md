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

Item | Unit | EAM | GAM | ESC | GPS | Vario
:--  | :--  |:--: |:--: |:--: |:--: |:--:
MinSpeed| km/h |    |  | | X |   
MaxSpeed| km/h |    |  | | X |   
NegDifference1| ??? |    |  | |  |   
PosDifference1| ??? |    |  | |  |   
NegDifference2| ??? |    |  | |  |   
PosDifference2| ??? |    |  | |  |   
MinHeight| m |    |  | | X | X  
MaxHeight| m |    |  | | X | X  
MaxDistance| km/h |    |  | | X |   
MinPowerVoltage| V |    |  | |  |   
MaxPowerVoltage| V |    |  | |  |   
MinSensor1Voltage| V |    |  | |  |   
MaxSensor1Voltage| V |    |  | |  |   
MinSensor2Voltage| V |    |  | |  |   
MaxSensor2Voltage| V |    |  | |  |   
MinCellVoltage| V |    |  | |  |   
MaxCurrent| A |    |  | |  |   
MaxUsedCapacity| mAh |    |  | |  |   
MinSensor1Temp| C |    |  | |  |   
MaxSensor1Temp| C |    |  | |  |   
MinSensor2Temp| C |    |  | |  |   
MaxSensor2Temp| C |    |  | |  |   
MaxServoTemp| C |    |  | |  |   
MinRPM| ??? |    |  | X |  |   
MaxRPM| ??? |    |  | X | |   
MinFuel| ml |    |  |  |  |   
MaxServoDifference| ??? |    |  | | X |   

![Graupner HoTT Telemetrie Adapter](http://www.klick-punkte.info/download/TauLabs/HoTT-Telemetrie_Warning.png)

### Enable PicoC

- ModuleSettings
 - AdminState
   - PicoC = Enable

### First Test
PicoC in Interactive-Mode 

- ModuleSettings
 - PicoCSettings
   - Startup = OnBoot
    - Source  = Demo

### Serial Port 

USB_VCPPort = PicoC
In this case you have a virtual serial parallel to you normal USB for GCS
If Source = Demo you see a counter written to you terminal. If this is ok, change Source to File and save the settings.

### Scripts

**Howto put a script to you board**

goto 
- Data Objects
 - PicoCStatus
   - Command = USARTmode

Goto to your terminal and enter **Ctrl-A** you should get **start of heading** as answer.
If yes, your terminal work well. On windows Putty didn't work for me. I use Tera Term.
You have the following commands in USARTmode:
- CTRL-A: Clear buffer, pointer to zero
- CTRL-B: Open buffer, all input goes to the buffer now
- CTRL-C: Block buffer, save pointer. Ctrl-B enable writing again
- CTRL-D: Block buffer, pointer to zero
- CTRL-E: read out the whole buffer

To write a file to the buffer, use this stepps:
1. Ctrl-A
2. Ctrl-B
3. Copy your source to clipboard
4. Send Clipboard to board (Ctrl-V in terminal)
5. Ctrl-C
6. Ctrl-D

now you can check the buffer with Ctrl-E. You should now see your source!

- Data Objects
 - PicoCStatus
   - Command = SaveFile or Idle

![PicoC Status](http://www.klick-punkte.info/download/TauLabs/PicoCStatus.png)

Should save the file to the flash or simply end the USARTmode.

Following some example scripts.

**Sonar HC-SR04**
- PPM+PWM+ADC
- OUT5 = Trigger, 
- IN2 = Echo

```
#include "system.h"
#include "pwm.h"
PWMFreqSet(2,10); /* set channel 5-6 to 10Hz */
PWMMinSet(5,0);   /* set channel 5 Min to 0 */
PWMValSet(5,10);  /* set channel 5 to 10µs pulse */
while (getchar() != 27) {
 float distance = PWMValGet(1)/58.0;
 printf("Distance = %f cm\n", distance);
 delay(500);
}
```

**Sinus-LED via Accessorychannel**

- Out5---470R---LED---GND
- GCS Output: Channel 5 set 0 to 20.000 and neutral to 10.000 
- MixerSettings / Mixer5Type / Accessory0

```
#include "system.h"
#include "math.h"

int main() {
 sync(0);
 float f = 0;
 while (!armed()) {
  AccessoryValSet(0,sin(f));
  f=f+0.1;
  printf("%f\n", sin(f));
  sync(20);
 }
 AccessoryValSet(0,-1);
 return 0;
}

exit(main());
```

### Headers and Functions
There are virtual header files in PicoC. They create functions for calculation and communication between the UAVObjects and the user script.

|Header|Function|Description
|:---:|:--- |:---
|built-in|void printf(char *, ...)
||char *sprintf(char *, char *, ...)
||char *gets(char *)
||int getchar()
||int putchar()
||void exit(int)| abort the script and write the value to Exit Value
|string.h|void strcpy(char *,char *)
||void strncpy(char *,char *,int)
||int strcmp(char *,char *)
||int strncmp(char *,char *,int)
||void strcat(char *,char *)
||char *index(char *,int)
||char *rindex(char *,int)
||int strlen(char *)
|math.h|float sin(float)
||float cos(float)
||float tan(float)
||float asin(float)
||float acos(float)
||float atan(float)
||float sinh(float)
||float cosh(float)
||float tanh(float)
||float exp(float)
||float fabs(float)
||float log(float)
||float log10(float)
||float pow(float,float)
||float sqrt(float)
||float round(float)
||float ceil(float)
||float floor(float)
|system.h|void delay(int)|delay for given ms-value
||void sync(int)|like delay but time synchronized. 0 resets interval
||int armed()|returns true when FlightStatus.Armed == Armed, otherwise false
||void AccessLevelSet(int)|set the UAVO access level. Used for security
||void ChangeBaud(long)|changes the rate of PicoC USART
||int TestValGet()|returns PicoCStatus.TestValue 
||void TestValSet(int i)|set PicoCStatus.TestValue to i
||float AccessoryValGet(int i)|returns AccessoryDesired.Instance[i].AccessoryVal
||void AccessoryValSet(int i,float f)|sets AccessoryDesired.Instance[i].AccessoryVal to f
||int TxChannelValGet(int i)|returns µs value of channel i from actual transmitter
|attitudeactual.h|float AttitudeActualRoll()
||float AttitudeActualPitch()
||float AttitudeActualYaw()
|baroaltitude.h|float BaroAltitudeAltitude()
||float BaroAltitudeTemperature()
||float BaroAltitudePressure()
|flightbatterystate.h|float FlightBatteryStateVoltage()
||float FlightBatteryStateCurrent()
||float FlightBatteryStateConsumedEnergy()
||float FlightBatteryStateEstimatedFlightTime()
|flightstatus.h|int FlightStatusArmed()
||int FlightStatusFlightMode()
||int FlightStatusControlSource()
|gpsposition.h|long GPSPositionLatitude()
||long GPSPositionLongitude()
|manualcontrol.h|FlightModeSet(int,int)
||void Stabilized1Set(int,int,int)
||void Stabilized2Set(int,int,int)
||void Stabilized3Set(int,int,int)
|pwm.h|void PWMFreqSet(int,unsigned int)
||void PWMMinSet(int,int)
||void PWMMaxSet(int,int)
||void PWMValSet(int,int)
||int PWMValGet(int)
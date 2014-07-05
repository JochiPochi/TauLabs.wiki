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

|Function (built-in)|Description
|:--- |:---
|char *sprintf(char *, char *, ...)|ansi c
|char *gets(char *)|ansi c
|int getchar()|get a char from stdIn (USART)
|int putchar(int)|put a char to stdOut (USART), returns the same char
|void exit(int)| abort the script and write the value to Exit Value

|Function (string.h)|Description
|:--- |:---
|void strcpy(char *,char *)|ansi c
|void strncpy(char *,char *,int)|ansi c
|int strcmp(char *,char *)|ansi c
|int strncmp(char *,char *,int)|ansi c
|void strcat(char *,char *)|ansi c
|char *index(char *,int)|ansi c
|char *rindex(char *,int)|ansi c
|int strlen(char *)|ansi c

|Function(math.h)|Description
|:--- |:---
|float sin(float)|sine
|float cos(float)|cosine
|float tan(float)|tangent
|float asin(float)|arc sine
|float acos(float)|arc cosine
|float atan(float)|arc tangent
|float sinh(float)|hyperbolic sine
|float cosh(float)|hyperbolic cosine
|float tanh(float)|hyperbolic tangent
|float exp(float)|e raised to the given power
|float fabs(float)|absolute value
|float log(float)|base 2 logarithm
|float log10(float)|base 10 logarithm
|float pow(float,float)|number raised to the given power
|float sqrt(float)|square root
|float round(float)|nearest integer
|float ceil(float)|nearest not less integer
|float floor(float)|nearest not greater integer

|Function (system.h)|Description|
|:--- |:---
|void delay(int)|delay for given milliseconds
|void sync(int)|like delay, but synchronized with last call. 0 resets interval
|int armed()|true when FlightStatusArmed=Armed, otherwise false
|void AccessLevelSet(int)|set UAVO access level. Used to secure some functions
|void ChangeBaud(long)|changes the PicoC USART rate
|int TestValGet()|PicoCStatusTestValue
|void TestValSet(int i)|PicoCStatusTestValue=i
|float AccessoryValGet(int i)|returns AccessoryDesired.Instance[i].AccessoryVal
|void AccessoryValSet(int i,float f)|sets AccessoryDesired.Instance[i].AccessoryVal to f
|int TxChannelValGet(int i)|returns µs value of channel i from actual transmitter

|Function (attitudeactual.h)|Description|
|:--- |:---
|float AttitudeActualRoll()|AttitudeActualRoll in degress
|float AttitudeActualPitch()|AttitudeActualPitch in degress
|float AttitudeActualYaw()|AttitudeActualYaw in degrees

|Function (baroaltitude.h)|Description|
|:--- |:---
|float BaroAltitudeAltitude()|BaroAltitudeAltitude in meters
|float BaroAltitudeTemperature()|BaroAltitudeTemperature in °C
|float BaroAltitudePressure()|BaroAltitudePressure in kPa

|Function (flightbatterystate.h)|Description|
|:--- |:---
|float FlightBatteryStateVoltage()|FlightBatteryStateVoltage in V
|float FlightBatteryStateCurrent()|FlightBatteryStateCurrent in A
|float FlightBatteryStateConsumedEnergy()|FlightBatteryStateConsumedEnergy in mAh
|float FlightBatteryStateEstimatedFlightTime()|FlightBatteryEstimatedFlightTime in sec

|Function (flightstatus.h)|Description|
|:--- |:---
|int FlightStatusArmed()|FlightStatusArmed (enum value)
|int FlightStatusFlightMode()|FlightStatusFlightMode (enum value)
|int FlightStatusControlSource()|FlightStatusControlSource (enum value)

|Function (gpsposition.h)|Description|
|:--- |:---
|long GPSPositionLatitude()|GPSPositionLatitude * 10^7 in degrees
|long GPSPositionLongitude()|GPSPositionLongitue * 10^7 in degrees

|Function (manualcontrol.h)|Description|
|:--- |:---
|FlightModeSet(int pos,int m)|ManualControlSettingsFlightModePosition[pos]=m
|void Stabilized1Set(int r,int p,int y)|ManualControlSettingsStabilization1Settings[Roll,Pitch,Yaw]=(r,p,y)
|void Stabilized2Set(int r,int p,int y)|ManualControlSettingsStabilization2Settings[Roll,Pitch,Yaw]=(r,p,y)
|void Stabilized3Set(int r,int p,int y)|ManualControlSettingsStabilization3Settings[Roll,Pitch,Yaw]=(r,p,y)

|Function (pwm.h)|Description|
|:--- |:---
|void PWMFreqSet(int c,unsigned int i)|ActuatorSettingsChannelUpdateFreq[c]=i
|void PWMMinSet(int c,int i)|ActuatorSettingsChannelUpdateFreq[c]=i
|void PWMMaxSet(int c,int i)|ActuatorSettingsChannelUpdateFreq[c]=i
|void PWMValSet(int c,int i)|ActuatorSettingsChannelUpdateFreq[c]=i
|int PWMValGet(int c)|µs-value from PWM input channel c
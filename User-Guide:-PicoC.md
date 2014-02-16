This site is a really first beginning.

During startup I will collect german information that I translate a little bit later.
But for me it's easier to do it this way ;)

Sorry.

### Enable PicoC

- ModuleSettings
 - AdminState
   - PicoC = Enable

### First Test
PicoC in Interactive-Mode 

- ModuleSettings
 - PicoCSettings
   - Startup = OnBoot
    - Source  = Interactive

### Scripts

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

### Working with PicoC

Source: **File**

- CTRL-A: Clear buffer, pointer to zero
- CTRL-B: Open buffer, all input goes to the buffer now
- CTRL-C: Block buffer, save pointer. Ctrl-B enable writing again
- CTRL-D: Block buffer, pointer to zero
- CTRL-E: show the howl buffer



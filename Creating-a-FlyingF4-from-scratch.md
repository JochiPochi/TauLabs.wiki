1. Buy an [STM32F4Discovery](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419)
2. [Buy a shield], [make your own](https://github.com/lilvinz/OpenPilot/wiki/Discovery-F4-what-this-is-about), or [wire it directly](https://github.com/TauLabs/TauLabs/blob/next/flight/targets/flyingf4/hw/pinout.txt).
3. [Flash the bootloader](Flashing-bootloaders)
4. [Flash the firmware](Flashing-firmware)

You now have a fully functional FlyingF4. Enjoy!

Blink codes for the red LED
 * 1 pulse - flash chip
 * 2 pulses - MPU6050
 * 3 pulses - HMC5883
 * 4 pulses - MS5611
 * 5 pulses - gyro I2C bus locked
 * 6 pulses - mag/baro I2C bus locked

Currently UART4, UART5 and ADC is not implemented. 
External SPI flash is disabled in default build.

![Flying F4 pinout](http://1.bp.blogspot.com/-vi_tCZpzKXc/VWspkfiCyLI/AAAAAAABI-M/qzHtAyHPRmc/s1600/flyingf4-pinout.PNG)


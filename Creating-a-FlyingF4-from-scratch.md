# Step by step

1. Buy an [STM32F4Discovery](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419)
2. Buy a shield with MPU6050, HMC5883, MS5611: [GY-86](http://www.aliexpress.com/premium/ms5611-hmc5883l-mpu6050.html?g=y&needQuery=n&SearchText=ms5611%2Bhmc5883l%2Bmpu6050&CatId=0&shipCountry=br&initiative_id=SB_20150531192116&SortType=total_tranpro_desc&filterCat=400103,523,4099&groupsort=1) is a good candidate
3. [Wiring](https://github.com/TauLabs/TauLabs/blob/next/flight/targets/flyingf4/hw/pinout.txt)
4. [Flash the bootloader](Flashing-bootloaders)
5. [Flash the firmware](Flashing-firmware)

You now have a fully functional FlyingF4. Enjoy!

# Walkthroughs

1. by [Lilvinz](https://github.com/lilvinz/OpenPilot/wiki/Discovery-F4-what-this-is-about) outdated
2. by [Murix](http://dronespersonalizados.blogspot.com.br/p/drone-usando-stm32f4.html) updated

# FrSky X8R SBUS input
To use UART1 as SBUS invert is required invert SBUS signal. 

![sbus inverter](http://2.bp.blogspot.com/-1-B-MJb7Vq0/VW5rRs5uF8I/AAAAAAABJDk/7Da6GpOz9O4/s1600/flyingf4-sbus-inverter.png)

** BOM List
* 1 x 4.7k ohm resistor
* 1 x 10k ohm resistor
* 1 x 2N3904 NPN transistor

# FrSky X8R SPort Telemetry
To use UART3 as SPort Telemetry is required invert both RX and TX.

![X8R Smart Port inverter](http://1.bp.blogspot.com/-nxLq2qQjY5Q/VXQx7mXd68I/AAAAAAABJPE/7I1K35pRT0A/s1600/smart-port-inverter.png)

# Diagnostics

Blink codes for the red LED
 * 1 pulse - flash chip
 * 2 pulses - MPU6050
 * 3 pulses - HMC5883
 * 4 pulses - MS5611
 * 5 pulses - gyro I2C bus locked
 * 6 pulses - mag/baro I2C bus locked

# Notes about current release

Currently UART4, UART5 and ADC are not implemented. 

External SPI flash is disabled in default build.

SBUS input in UART1 require external sbus inverter.

UART1 is RX only

FrSky Hub Sensor in any uart required external single inverter.

FrSky Smart port work only in uart 2 and 3 and require dual inverter.

# Wiring / Pinout

![Flying F4 pinout](http://4.bp.blogspot.com/-Kz1FhGvOTew/VXQftSJl_XI/AAAAAAABJO0/uw-f7BqcKHI/s1600/flyingf4-pinout-x8r-apm.PNG)
* X8R SBus required one single channel inverter
* X8R Sport required dual channel inverter 
* D8R-II-Plus required one single channel inverter
* ADC max voltage is 3.3V, APM PM output 3.3V @ 60A



 


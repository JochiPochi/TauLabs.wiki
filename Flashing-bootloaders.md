The bootloader is what allows you to upgrade your firmware at any time. Before we can install the firmware, we first have to flash the bootloader.

These steps assume you have already gotten a compiled firmware and GCS for your target board. If you have not, please go to www.taulabs.org and request help, as these wiki instructions will need to be updated.

# Windows

* Install the ST-Link Utility from here [stm32_st-link_utility.zip](http://www.st.com/internet/com/SOFTWARE_RESOURCES/TOOL/DEVICE_PROGRAMMER/stm32_st-link_utility.zip)
* Connect the STM32F3Discovery board using the mini-usb connector marked `USB ST-LINK`
* Start STM32 ST-LINK Utility
* Select Target->Connect from the menu
* Select Target-> Erase Chip from the menu
* Select File -> Open File... from the menu
* Choose the appropriate bootloader. Tau Labs bootloaders are prefaced by `bl_`. For instance, if you are flashing the FlyingF3, this will be in builds/bl_flyingf3/bl_flyingf3.bin
* Confirm the dialog box which asks to write the data to the target
* Close the software

# Linux and Mac OS X
### stlink/GDB 

(There is an interesting project [QStlink2](http://code.google.com/p/qstlink2/) that will eventually allow this to be done with point and click, but until then the approach is a little less user-friendly.)

This assumes you have already installed the ARM-none-eabi tool chain

* Clone [texane/stlink](https://github.com/texane/stlink) `git clone https://github.com/texane/stlink.git`
* As of 2013-01-22, stlink is compiled with
* `cd stlink`
* `./autogen.sh` You need to have autoconf installed (sudo apt-get install autoconf)
* `./configure`
* `make`
* `./st-util`
* In another terminal window, go to the Tau Labs software directory and run `arm-none-eabi-gdb build/bl_XXX/bl_YYY.elf`, where XXX and YYY are the name of the target. For instance, for the FlyingF3, you would type `arm-none-eabi-gdb build/bl_flyingf3/bl_flyingf3.elf`
* At the (gdb) prompt, type `tar extended-remote :4242`
* After it finishes, type `load`. You should see something like:

> Loading section .text, size 0x356b lma 0x8000000

> Loading section .data, size 0x11c lma 0x8003574

> Loading section .boardinfo, size 0x80 lma 0x8003f80

> Start address 0x8000000, load size 14087

> Transfer rate: 9 KB/sec, 4695 bytes/write.

* You can now leave gdb with `quit`

### OpenOCD

There's an easier method using the Makefile and openocd:

cd into \<TauLabs\> directory and run
 
> make openocd_git_install

That will create a local copy of openocd in your \<TauLabs\>/tools/ directory.
You can then flash the bootloader using following command:

> make bl_flyingf3_program

and you're done :)



You can check that the bootloader was successfully written by unplugging and replugging the USB cable. The blue LED should begin [slowly pulsing](https://vimeo.com/57937558). This means that the bootloader is running, but that there is no valid autopilot firmware. Advance to the next step to [rescue the firmware](Flashing-firmware).
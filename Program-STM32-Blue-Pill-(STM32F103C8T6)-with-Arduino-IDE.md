[STM32 Blue Pill](https://www.sgbotic.com/index.php?dispatch=products.view&product_id=3043) is a feature-rich development board based on STM32F103C8T6 processor - a 32-bit ARM Cortex M3 processor running at 72MHz frequency. Unlike the common Arduino board which is easy to use, programming the STM32 Blue Pill can be confusing especially for a new user.

There are several ways to program the STM32 Blue Pill with Arduino IDE - some require external hardware, others just need an USB cable. In the following guide, we will cover three common methods of downloading the sketch in Arduino IDE:

[Arduino HID bootloader](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#HIDBootloader)   
[ST-Link compatible emulator and programmer](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#stlink)   
[USB to 3.3V TTL adapter](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#ftdi)   
So roll up our sleeves and get started.

# Download and install Arduino IDE  
The first thing you need to do is to download and install the Arduino IDE to your computer. You can get the latest version from the official Arduino   website: https://www.arduino.cc/en/Main/Software  

Follow the link below to install the Arduino IDE:

Windows: https://www.arduino.cc/en/Guide/Windows  
Mac OSX: https://www.arduino.cc/en/Guide/MacOSX  

# Install STM32 Add-on to Arduino IDE  
In your Arduino IDE, go to File > Preferences  

Add the URL below to Additional Board Manager URLs text box:  

https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json  
If the text box is not empty, you can separate the URLs with a comma.  
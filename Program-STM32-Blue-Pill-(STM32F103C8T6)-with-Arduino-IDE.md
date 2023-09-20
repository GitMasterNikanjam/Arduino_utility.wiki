**STM32 Blue Pill** is a feature-rich development board based on STM32F103C8T6 processor - a 32-bit ARM Cortex M3 processor running at 72MHz frequency. Unlike the common Arduino board which is easy to use, programming the STM32 Blue Pill can be confusing especially for a new user.

There are several ways to program the STM32 Blue Pill with Arduino IDE - some require external hardware, others just need an USB cable. In the following guide, we will cover three common methods of downloading the sketch in Arduino IDE:

[Arduino bootloader for program through USB Port](#sec1)   
[STMCUBE programmer Software](#sec2)   
[USB to 3.3V TTL adapter](#sec3)   

So roll up our sleeves and get started.

## Download and install Arduino IDE  
The first thing you need to do is to download and install the Arduino IDE to your computer. You can get the latest version from the official Arduino   website: https://www.arduino.cc/en/Main/Software  

Follow the link below to install the Arduino IDE:

Windows: https://www.arduino.cc/en/Guide/Windows  
Mac OSX: https://www.arduino.cc/en/Guide/MacOSX  

## Install STM32 Add-on to Arduino IDE  
In your Arduino IDE, go to **File > Preferences**   
Add the URL below to **Additional Board Manager URLs** text box:  

``` https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json ```

If the text box is not empty, you can separate the URLs with a comma.  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/7c0d3eaa-d398-493a-a76e-7026bf11777d)  

Go to **Tools > Board > Boards Manager** 

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/774b7a96-0794-4e92-ad75-219fbbf1e5de)

Search for **STM32**, select latest version and click **Install**.  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/725b1de6-9fd3-4356-89e8-a78ff6c8efd3)

There are a few megabytes of data to download and install, so be patient.

Once the installation is completed, quit and restart the Arduino IDE.
<a name="sec1"></a>
## 1. Arduino bootloader (Windows & Mac OSX)
The STM32 Blue Pill is pre-flashed with Arduino bootloader which allows you to download the sketch through the Type-C connector.

*NOTE: Using JLink / ST-Link dongle or USB to 3.3V TTL adapter to program the board will erase this bootloader.*

we will learn how to program STM32 Blue Pill through USB port by uploading Bootloader to the board. It is a step by step guide which will help you to install STM32 Bootloader and then program your Blue Pill through the micro USB port using Arduino IDE.

The STM32 Blue Pill comes with a micro USB port but it does not contain the Arduino ready boot loader. Therefore, we use USB-TTL converter to upload code as the board is not discoverable if connected through the USB port. Moreover, as seen in previous STM32 Blue Pill tutorials, in order to successfully upload code we had to move the BOOT jumper from 0 to 1 to enable the microcontroller to go into programming mode. Therefore, in order to utilize the USB port of Blue Pill ad upload code just like with other microcntrollers like Arduino, ESP32 etc. we will install the bootloader. Follow this step by step guide to successfully blink the onboard LED of your Blue Pill with Arduino IDE through the micro USB port.

### Prerequisites
Before we move ahead, let us list the hardware components and the software packages that will be required for this guide.

### Hardware Required
STM32F103C8 Board
USB-TTL Converter
Connecting Wires
Breadboard
1.5k ohm resistor (if required)

### Software Required

[STM32 Flash Loader (Download from this link)](https://www.st.com/en/development-tools/flasher-stm32.html)  
[STM32duino Bootloader generic_boot20_pc13.bin (Download from this link)](https://github.com/rogerclarkmelbourne/STM32duino-bootloader/blob/master/binaries/generic_boot20_pc13.bin)  
[STM32 USB Mini Driver (Download from this link)](https://codeload.github.com/rogerclarkmelbourne/Arduino_STM32/zip/794d078de080054ea39095f8980bdcc2de9f3020)  

<a name="sec2"></a>
## 2. STMCUBE Programmer (Windows only)

There are many software programmer eg (CUBE Programmer, ST-LINK Utility, STM32 Flashloader).  
it can choose any software to upload binary code to STM microcontroller.  
at this, we want introduce use STMCUBE Programmer software for upload custom binary code that exported from arduino ide.  

This method just used when the compiled binary of arduino code existed.   
*NOTE: Using JLink / ST-Link dongle to program the board will erase the Arduino bootloader.*

For Export compiled binary code in arduino got to **Sketch -> Export Compile Binary**

![Screenshot (9)](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/ebdfba5a-e085-4e8d-8077-2553a8aad6a5)

### Install STM32CubeProg
Download and install STM32CubeProg from ST.com: https://www.st.com/en/development-tools/stm32cubeprog.html

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/52fab78f-7870-4801-ba46-9ae1a07d5f92)

Start the STM32CubeProg. It will look like this:   

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/3959016b-be0a-420d-85b0-19b377caf934)   

### Connect STM32 Blue Pill to ST-Link compatible Emulator And Programmer dongle
Follow the wiring diagram below to connect the STM32 Blue Pill to ST-Link compatible Emulator And Programmer dongle.

<html>
<body>
<!--StartFragment-->

STM32 Blue Pill | ST-Link compatible Dongle
-- | --
GND | GND
SCK | SWCLK
DIO | SWDIO
3V3 | 3.3V

<!--EndFragment-->
</body>
</html>

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/53fbe11e-fdfe-40a0-bafc-f99af133a2a8)  

Connect the dongle to your computer. **NOTE: Do not connect STM32 Blue Pill to computer via Type-C USB cable.**


Start the STM32CubeProg. In the top right corner, below the **Not Connected** message, find the dropdown to the left of the **Connect** button

Select **ST-Link** and Click **Connect** button.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/974d6202-60c4-429a-a10f-1613e23156e3)

You should see the **Target information** panel in the bottom right corner.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/34861347-43dc-4b55-a153-22168f7e2bd8)

Select binary file path and click on start programming.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/08fadc67-2444-4ad9-92da-11a8ebac01dc)

Now The application can run on Bluepill board. 

<a name="sec3"></a>
## 3. USB to 3.3V TTL adapter (Windows only)
*NOTE: Using USB to 3.3V TTL adapter to program the board will erase the Arduino bootloader.*

### Wiring
Follow the wiring digram below to connect the STM32 Blue Pill to USB to 3.3V TTL adapter.
<html>
<body>

<!--StartFragment-->

STM32 Blue Pill | USB to 3.3V TTL Adapter
-- | --
3.3V | 3.3V
GND | GND
A10 | RX
A9 | TX

<!--EndFragment-->
</body>
</html>

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/b34e3a86-1062-4913-b2f6-bea8a507af10)

Connect the adapter to your computer. **NOTE: Do not connect STM32 Blue Pill to computer via Type-C cable.**

Setup Arduino IDE  
Follow instructions above to install the STM32 Add-on to Arduino IDE.

Set the Upload method to **(Serial)**

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/cd3e2288-760a-4614-b0d1-656445d8fe37)

These are your Tool configurations:

![Screenshot (8)](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/d6927569-1a6f-4d8f-91e6-aafa6d822b15)

### Upload sketch
Create a **LED blink sketch**.

Set the STM32 Blue Pill to **bootloader mode** using both BOOT0 connected to 3.3V and Push NRST button to reboot the board.

Click on the upload button to compile and upload the code to STM32 Blue Pill.

Once the sketch is successfully uploaded, the blue LED should blink at 0.1 second interval
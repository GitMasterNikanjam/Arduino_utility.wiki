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

Add the URL below to **Additional Board Manager URLs** text box:  

https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json  
If the text box is not empty, you can separate the URLs with a comma.  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/7c0d3eaa-d398-493a-a76e-7026bf11777d)  

Go to Tools > Board > Boards Manager  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/774b7a96-0794-4e92-ad75-219fbbf1e5de)

Search for STM32, select latest version and click Install.  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/725b1de6-9fd3-4356-89e8-a78ff6c8efd3)

There are a few megabytes of data to download and install, so be patient.

Once the installation is completed, quit and restart the Arduino IDE.

1. Arduino bootloader (Windows & Mac OSX)
The STM32 Blue Pill is pre-flashed with Arduino bootloader which allows you to download the sketch through the Type-C connector.

NOTE: Using JLink / ST-Link dongle or USB to 3.3V TTL adapter to program the board will erase this bootloader.

Setup Arduino IDE
Connect STM32 Blue Pill to your computer USB port.

From the Tools > Board > STM32 Board, select Generic STM32F1 series  

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/85570a94-ce8f-4e54-8955-67cc194f4902)  

Select Tools > Board Part Number > Blue Pill F103C8

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/ba7c9454-6cf6-4f2f-a1f1-a2ff7cf73e83)

Under USB Support, select CDC (generic "Serial" supersede U(S)ART)

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/ef68dfcf-c043-46af-9f5c-9b7871ef8e3a)

Under Upload method, select HID Bootloader 2.2

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/2ccea596-1f82-4b0e-a8ea-81e1359bd757)

Finally select COM port that is assigned to the STM32 Blue Pill. For Windows, you can check the assigned COM port in Device Manager.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/513d690e-ee88-4d96-9cdb-a0f09802f25e)

These are your Tool configurations:

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/94a75a5d-60d0-480a-a69f-e98e8cb27a58)

Upload sketch
Create new sketch and copy / paste the code below:

/*
  Blink onboard LED at 0.1 second interval
*/
void setup() {
  // initialize digital pin PB2 as an output.
  pinMode(PB2, OUTPUT); // LED connect to pin PB2
}
void loop() {
  digitalWrite(PB2, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for 100mS
  digitalWrite(PB2, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for 100mS
}
Click on the upload button to compile and upload the code to STM32 Blue Pill.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/8e25572c-9dd0-4a74-9a6a-7d5d349a5b2d)

You should see the blue LED blink at 0.1 second interval.


2. STM32 Emulator And Programmer Dongle (Windows only)
NOTE: Using JLink / ST-Link dongle to program the board will erase the Arduino bootloader.


Install STM32CubeProg
Download and install STM32CubeProg from ST.com: https://www.st.com/en/development-tools/stm32cubeprog.html

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/52fab78f-7870-4801-ba46-9ae1a07d5f92)

Start the STM32CubeProg. It will look like this:

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/3959016b-be0a-420d-85b0-19b377caf934)

Close the STM32CubeProg.

Connect STM32 Blue Pill to ST-Link compatible Emulator And Programmer dongle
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

Connect the dongle to your computer. NOTE: Do not connect STM32 Blue Pill to computer via Type-C USB cable.


Set the STM32 Blue Pill to bootloader mode using both BOOT0 and NRST button:
![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/4bcc248d-9510-4557-b445-5c181663d462)

press and hold the BOOT0 button
press and release NRST (reset) button to power cycle the processor
release BOOT0 button
Start the STM32CubeProg. In the top right corner, below the Not Connected message, find the dropdown to the left of the Connect button

Select ST-Link and Click Connect button.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/974d6202-60c4-429a-a10f-1613e23156e3)

You should see the Target information panel in the bottom right corner.

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/34861347-43dc-4b55-a153-22168f7e2bd8)

Now close the STM32CubeProg and start Arduino IDE.

Setup Arduino IDE
Follow instructions above to [install the STM32 Add-on to Arduino IDE](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#STM32core).

Select Tools > USB Support, select None


![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/4b482e03-5ede-4add-878d-b2f4f90fcd48)

Set the Upload method to STM32CubeProgrammer(SWD)

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/39efe3be-885e-448e-8a21-b44ae78a6367)

These are your Tool configurations:

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/bcac7522-831e-4ae0-93b6-7fbf722518e6)

Upload sketch
Create a [LED blink sketch](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#ledblinksketch).

Set the STM32 Blue Pill to [bootloader mode](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#bootloader) using both BOOT0 and NRST button

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/2233cf42-62df-453f-817c-74b7f334e87c)

Click on the upload button to compile and upload the code to STM32 Blue Pill. The uploading speed of using ST_Link dongle is significantly faster than the Arduino bootloader.

Once the sketch is successfully uploaded, the blue LED should blink at 0.1 second interval.

3. USB to 3.3V TTL adapter (Windows only)
NOTE: Using USB to 3.3V TTL adapter to program the board will erase the Arduino bootloader.

Install STM32CubeProg
Follow the instructions above to [install STM32CubeProg](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#STM32CubeProg) to your computer.

Wiring
Follow the wiring digram below to connect the STM32 Blue Pill to [USB to 3.3V TTL adapter](https://www.sgbotic.com/index.php?dispatch=products.view&product_id=765):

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

Connect the adapter to your computer. NOTE: Do not connect STM32 Blue Pill to computer via Type-C cable.

Setup Arduino IDE
Follow instructions above to install the [STM32 Add-on to Arduino IDE](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#STM32core).

Set the Upload method to STM32CubeProgrammer (Serial)

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/e4c88a6c-b270-45b0-aed2-f4519c78fb6d)

These are your Tool configurations:

![image](https://github.com/GitMasterNikanjam/Arduino_utility/assets/19185155/c7d0b7a5-7e67-485e-b315-bd355d24e257)

Upload sketch
Create a [LED blink sketch](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#ledblinksketch).

Set the STM32 Blue Pill to [bootloader mode](https://www.sgbotic.com/index.php?dispatch=pages.view&page_id=48#bootloader) using both BOOT0 and NRST button.

Click on the upload button to compile and upload the code to STM32 Blue Pill.

Once the sketch is successfully uploaded, the blue LED should blink at 0.1 second interval.
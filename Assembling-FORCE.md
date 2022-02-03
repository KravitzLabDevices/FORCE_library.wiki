## Software Instructions 

1. Download Arduino IDE 
First, install the FORCE library from the Arduino IDE. This is done by searching for the FORCE library in the Arduino library manager and installing the latest version. Install Force only, the dependency libraries will be installed later on. The library manager is opened using Tools > Manage Libraries. 
You can explore the example programs by clicking File > Examples > Force. 

1. Install relevant Arduino boards to run the Adalogger MO and Feather m4
You will also need to add the board being used, the AdaFruit Feather M4 Express. 
Tools > Board: > Board Manager > 
And then search and install AdaFruit SAMD Boards.  
Then select Tools > Board > AdaFruit Feather M4 Express. 
If the appropriate board is not selected there will be errors when compiling, most likely about the analog resolution. 

1. Install relevant libraries
Required Libraries 
 * - HX711 Arduino Library (v0.7.4) by Bogdan Necula, Andreas Motl
 * - SdFat - Adafruit Fork (v1.2.3) by Bill Greiman
 * - RTClib (v1.13.0) by Adafruit
 * - Adafruit ST7735 and ST7789 Library (v1.7.2) by Adafruit
 * - Adafruit seesaw Library (v1.4.2) by Adafruit
 * - Adafruit Neopixel (v1.8.0) by Adafruit
 * - Adafruit GFX Library (v1.10.7) by Adafruit
 * - Adafruit Adafruit_SPIFlash (v3.4.1) by Adafruit

## Assembly Instructions
1. Order the PCB
FORCE uses a custom printed circuit board (PCB) to minimize wiring and increase reliability of the electronics. The BRD file (what you use to order the PCB) is in the files area. 

1. Populate the PCV
Start by soldering on all seven headers. These include:
* two short female headers for the Adalogger (one 12 pin, one 16 pin)
* one short female headers for each Load Cell Amplifier (5 pin) 
* one male header for the solenoid power (two pin)
* a six pin for the noise generator(?)
* one female aux header (?) (3 pin)  
* An optional switch can be added at sw1
IMPORTANT! Solder all of these onto the BACK of the PCB, the side that says FORCE in white lettering and has no individual pin labels.

Next, solder the desired number of BNC headers. 
1. Solder headers onto Adafruit breakout boards
Solder male headers onto 3 Adafruit breakout boards: each Load Cell Amplifer and the Seesaw feather screen. Solder male stacking headers undo the Feather m4 Express and the A. Put Adalogger the coin cell battery into the Adaloger breakout at this point.

1. Download FORCE sketch and flash FFED3
1. Print 3d Parts
1. Purchase the following small hardware parts 
1. Mount electrics 
ect ... 


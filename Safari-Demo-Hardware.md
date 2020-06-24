1. [Components](#components)
2. [Board Preparation and Assembly](#board-preparation-and-assembly)
3. [Block Diagram](#system-block-diagram)

## Components
To run the customer demo here are the recommended components (all available at Arrow.com): 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari-Kit-Unassembled.JPG"
   </p>

1. Arrow Safari multi-sensor input 96Boards mezzanine card p/n 96B-05SENSORADC-V2.0-ARROW
2. [Novtech Meerkat 96Board](https://www.arrow.com/en/products/meerkat-001-013-0202/novtech-inc) 
3. 12V/2A Power Supply for Meerkat (not shown, may be ordered with Meerkat board)
4. Analog Devices [ADXL203EB](https://www.arrow.com/en/products/adxl203eb/analog-devices) accelerometer eval board and 4-pin connector [cable](https://www.arrow.com/en/products/search?datasheets=true&selectedType=product&q=IDSS-04-S-06.00-ST4)(not shown)
5. Adafruit [3290](https://www.arrow.com/en/products/3290/adafruit-industries) PT100 RTD temperature probe
6. Sparkfun [CAB-12977](https://www.arrow.com/en/products/cab-12977/sparkfun-electronics) UART-to-USB cable (not shown) 
7. Precision [5.11kohm resistor](https://www.arrow.com/en/products/search?cat=&q=YR1B5K11CC+&r=true) 0.1% 15ppm 1/4W through-hole mount (not shown)
8. [8GB or larger MicroSD card](https://www.arrow.com/en/products/3259/adafruit-industries) (not shown)


The only other requirements are:
* PC running Windows 10
* Small pieces of 22-24 gauge wire for connecting RTD temp sensor
* Internet access for downloading software GUI


## Board Preparation and Assembly

A. Insert Memory Card

Insert microSD card containing Linux OS and Safari demo into Meerkat. If you have a blank SD card and need to download image [click here](https://github.com/ArrowElectronics/arrow-safari/wiki/How-to-Update-Image) for instructions. 

B. Set DIP Switch to Boot from SD Card

Turn the Meerkat board over and identify the small DPDT DIP switch on the bottom. Make sure both switches 1 and 2 are in the ON position as shown.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_bottom_DIP.jpeg"/>
   </p>

C. Bend Connector to Provide Clearance

Before connecting the Safari and Meerkat boards together it is necessary to modify one of the connectors. This will provide clearance for the Safari board and allow access to pins which are needed for the UART connection. Very carefully bend the 3 pins on connector J3 located next to the power input jack on the Meerkat board taking special care not to rip it off the board while doing so. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_top_pins.jpeg"/>
   </p>
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_side_pins.jpeg"/>
   </p>

D. Connect the UART-to-USB cable to these 3 pins as follows:
Black wire/GND to pin 'B'
Yellow wire/RXD to pin 'W'
Orange wire/TXD to pin 'G'
Leave the Red/VCC wire unconnected as it is not needed
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg"/>
   </p>

E. Assemble Safari board on top of Meerkat board using the mating low-speed connectors on each board. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari-Kit-Assembled.jpg"/>
   </p>

F. Set jumpers on top of Safari board as follows: 
JP1 and JP3 off, JP2 and JP4 on; this enables the resistive dividers on inputs IN6 and IN7.
JP5 across pins 1-2 and JP6 across pins 3-4; this enables U5 the on-board precision voltage reference for the ADC. 

|Jumper|Settings| Description
-------|--------|-------------
|JP1|off|enables 30.9k resistor R6A for resistive divider on input IN6
|JP2|on|enables 100k resistor R6B for resistive divider on input IN6
|JP3|off|enables 30.9k resistor R6A for resistive divider on input IN7
|JP4|on|enables 100k resistor R6B for resistive divider on input IN7
|JP5|across pins 1-2|enables positive output (2.5V) from precision voltage reference
|JP6|across pins 3-4|enables negative output (GND) from precision voltage reference

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/test_jumpers.PNG"/>
   </p>

## System Block Diagram
### The Safari Customer Demo is comprised of these components as indicated by the picture (sensors not shown):
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari%2BMeerkat_Block.PNG"/>
   </p>

### [Next-Power Test](https://github.com/ArrowElectronics/arrow-safari/wiki/Power-Test)
#### Go to [Home](https://github.com/ArrowElectronics/arrow-safari/wiki)
1. [Components](#components)
2. [Assemble Boards](#assemble-boards)
3. [Power Test](#power-test)
4. [Input Continuity Test]()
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


## Assemble Boards

A. Insert Memory Card

Insert microSD card containing Linux OS and Safari demo into Meerkat. If you have a blank SD card and need to download image [click here](https://github.com/ArrowElectronics/arrow-safari/wiki/How-to-Update-Image) for instructions. 

B. Boards and USB connection

1. Turn the Meerkat board over and identify the small DPDT DIP switch on the bottom. Make sure both switches 1 and 2 are in the ON position as shown.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_bottom_DIP.jpeg"/>
   </p>

2. Before connecting the Safari and Meerkat boards together it is necessary to modify one of the connectors. This will provide clearance for the Safari board and allow access to pins which are needed for the UART connection. Very carefully bend the 3 pins on connector J3 located next to the power input jack on the Meerkat board taking special care not to rip it off the board while doing so. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_top_pins.jpeg"/>
   </p>
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_side_pins.jpeg"/>
   </p>

3. Connect the UART-to-USB cable to these 3 pins as follows:
Black wire/GND to pin 'B'
Yellow wire/RXD to pin 'W'
Orange wire/TXD to pin 'G'
Leave the Red/VCC wire unconnected as it is not needed
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg"/>
   </p>

4. Assemble Safari board on top of Meerkat board using the mating low-speed connectors on each board. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari-Kit-Assembled.jpg"/>
   </p>

C. Power Test

Before connecting the sensors it is a good idea to test the power to both the Meerkat and Safari boards first. 
1. Plug AC-to-DC power supply into AC wall outlet and insert barrel jack into receptacle on the Meerkat board.
2. Check that all 4 LEDs on the Safari- red, blue, yellow, green- are on. These LEDs correspond to the following power supplies:
</p>
Red: 5VDC output from Meerkat
</p>

Blue: 1.8VDC output from Meerkat
</p>

Yellow: 3.3VDC supply 'AVDD' on Safari board
</p>

Green: 1.8VDC supply 'IOVDD' on Safari board

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Power_LEDs.jpeg"/>
   </p>
3a. If these are all lit up, we are ready to go to the next step which is a continuity test. It enables you to input a voltage to all 16 inputs and check that they are being read by the ADC. To do this test click [here](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Test-Mode). After this proceed with connecting the sensors. 

3b. If the LEDs are not all lit up, there is a problem with a power supply. Using a multimeter and the [schematics](https://github.com/ArrowElectronics/arrow-safari/blob/master/Safari_v2_schematics_all.pdf), troubleshoot and identify the problem and fix before proceeding.


D. Accelerometer 

Connect 4-pin connector cable to the ADXL203EB accelerometer board leaving pin ST unconnected. Identify the color of the wire connected to pin +V on the ADLX203EB; connect the other end to Safari board connector J1 pin 1 (AVdd) and tighten down using a small screwdriver. Similarly connect the wire on pin X to J1 pin 2 (IN0) on Safari, and the wire on pin G to J1 pin 4 (ground). See picture below.

E. RTD Temperature Probe

This is a little tricky. Using 22-26 gauge insulated wire, cut small pieces and insert into terminal J2 on Safari as shown in these diagrams, tightening down on corresponding screws.
1. Connect wire between pins IN2 and REF+
2. Connect wire between pins IN3 and IN5
3. Connect wire between pins REF- and IN4
4. Connect precision resistor between REF+ and REF-
5. Now take the RTD probe and determine which two wires are connected together at one end by using an ohmmeter. Resistance should be approximately zero ohms. Take the wire which is not connected directly to the others (resistance approx 100 ohms) and connect to J2 pin 6 (IN4) (will have to loosen screw first). Take one of the remaining wires and connect to J2 pin 5 (IN5) and the other wire to J2 pin 6 (HDRM).

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Sensor_Wiring.JPG"
   </p>

You are now ready to move on to the section on running the [customer demo](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-Customer-Demo).

## System Block Diagram
### The Safari Platform Demo is comprised of these components as indicated by the picture:
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari%2BMeerkat_Block.PNG"/>
   </p>


#### Go to [Home](https://github.com/ArrowElectronics/arrow-safari/wiki)
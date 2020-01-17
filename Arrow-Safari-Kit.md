# Safari Kit
1. [Kit Contents](#kit-contents)
2. [Assembling Kit](#assembling-the-kit)
3. [Block Diagram](#system-block-diagram)
## Kit Contents
The Arrow Safari Kit comes with almost everything you need to get up and running with a multiple-sensor solution. 

[INSERT PHOTOS OF THE 2 BOARDS, 2 SENSORS, P/S, UART-TO-USB CABLE, PRECISION RESISTOR]

1. Arrow Safari multi-sensor input 96Boards mezzanine card
2. Novtech Meerkat 96Board 
3. Power Supply
4. Analog Devices ADXL203EB accelerometer eval board
5. Adafruit 3290 PT100 RTD temperature probe
6. UART-to-USB cable
7. Precision 5.11kohm resistor 1/4W through-hole mount
8. 8GB MicroSD card

The only other requirements are:
* PC running Windows 10
* Small pieces of 22-24 gauge wire for connecting RTD temp sensor
* Internet access for downloading software GUI

## Assembling the Kit
* PUT INSTRUCTIONS AND DIAGRAMS HERE
Assemble Safari board on top of Meerkat board using the low-speed and high-speed connectors
*Accelerometer
Connect 4-pin connector cable to the ADXL203EB accelerometer board leaving pin ST unconnected. Identify the color of the wire connected to pin +V; using a small screwdriver connect the other end to Safari board connector J1 pin 1 (AVdd) and tighten down. Similarly connect the wire on pin X to J1 pin 2 (IN0) on Safari, and the wire on pin G to J1 pin 4 (ground).

*RTD Temperature Probe
This is a little tricky. 

## System Block Diagram
### The Safari Platform Demo is comprised of these components as indicated by the picture:
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari%2BMeerkat_Block.PNG"/>
   </p>


#### Go to [Home](https://github.com/ArrowElectronics/arrow-safari/wiki)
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
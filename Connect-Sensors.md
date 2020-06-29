The demo software allows you to connect an accelerometer, RTD temperature probe and a differential pressure sensor and view the outputs.
Here are instructions:

## Accelerometer 

Connect 4-pin connector cable to the ADXL203EB accelerometer board leaving pin ST unconnected. Identify the color of the wire connected to pin +V on the ADLX203EB; connect the other end to Safari board connector J1 pin 1 (AVdd) and tighten down using a small screwdriver. Similarly connect the wire on pin X to J1 pin 2 (IN0) on Safari, and the wire on pin G to J1 pin 4 (ground). See picture below.

## RTD Temperature Probe

This is a little tricky. Using 22-26 gauge insulated wire, cut small pieces and insert into terminal J2 on Safari as shown in these diagrams, tightening down on corresponding screws.
1. Connect wire between pins IN2 and REF+
2. Connect wire between pins IN3 and IN5
3. Connect wire between pins REF- and IN4
4. Connect precision resistor between REF+ and REF-
5. Now take the RTD probe and determine which two wires are connected together at one end by using an ohmmeter. Resistance should be approximately zero ohms. Take the wire which is not connected directly to the others (resistance approx 100 ohms) and connect to J2 pin 6 (IN4) (will have to loosen screw first). Take one of the remaining wires and connect to J2 pin 5 (IN5) and the other wire to J2 pin 6 (HDRM).

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/sensor_hookup.JPG"
   </p>

## Pressure Sensor
1. Connect wiring harness to the pressure sensor
2. Connect wires for OCS and GND together (pins 3 and 1- see diagram) then connect to AGND on board
3. Connect wire from VDD on sensor (pin 2) to AVDD on board
4. Connect wire from AOUT on sensor (pin 4) to IN6 on board
5. Make sure jumper is connected across pins on connector JP2 as shown. This enables the resistive divider which scales the pressure sensor's 0-3.3V output to 0-2.5V so it does not exceed the input range of the AD7124 when used with the on-board 2.5V reference.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/jumper_JP2.JPG"/>
   </p>


### [Next- Running the Demo](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)

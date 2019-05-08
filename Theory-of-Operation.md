1. [Description of data flow](#description-of-data-flow)
2. [Using WiFi and the Serial cable](#Using-WiFi-and-the-Serial-cable)
3. [Using the Serial cable only](#Using-the-Serial-cable-only)
4. [ADC Configuration Settings](#ADC-Configuration-Settings)
5. [Sensor conversion formulas](#Sensor-Conversion-Formulas)


## Description of data flow-
As mentioned previously there are 2 ways in which data can be sent from the Safari board to the user’s PC. One uses WiFi for the temperature and pressure data and the serial cable for the accelerometer data. This is useful for example if someone would like to view temperature and pressure data remotely. The other method uses the serial cable for all data.
### Using WiFi and the Serial cable
When you first start up the GUI it goes through these steps:
1.	Checks laptop system time, writes value to MCU (Meerkat)
2.	Reads WiFi MAC address from Meerkat
3.	This is then converted into a device name and device UID (unique identifier).
4.	The GUI will search Arrow Connect for the UID of your particular demo unit. It will then establish an MQTT connection between the User’s PC and Arrow Connect.
5.	The GUI then checks that the Meerkat ‘s WiFi network connection is operational.  If it is working, the user’s PC will display a message that it is up and running.
6.	User can then view the data on the GUI.

### Using the Serial cable only
1.	GUI checks for WiFi connection between Meerkat and the cloud. 
2.	As a result of no WiFi connection, all sensor data is sent serially over the UART-to-USB connection.  

Accelerometer goes directly across UART serial connection to PC
RTD and Pressure Sensor goes across WiFi to Arrow Connect, back to user’s PC 
If there is no WiFi, all sensor data goes across serial connection

### ADC Configuration Settings
For the demonstration, the AD7124-8 has been configured as shown here:

Global Settings
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/global_config.JPG"/>
   </p>

Individual Channel Settings
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/channel_config.JPG"/>
   </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Theory-of-Operation)

### Sensor Conversion Formulas
The 3 sensors used in the demonstration all output analog voltages. Conversion from V to g’s, degC, Pa is done by the MCU residing on the Meerkat board. Note: each formula is specific to the particular sensors used in the demo and may not be accurate if alternate sensors are connected.

#### Accelerometer (motor vibration)- [Analog Devices ADXL203CE](https://www.arrow.com/en/products/adxl203eb/analog-devices) <br>
Range: +/-1.7g <br> 
Output(V)= Vdd/2 +/- 620mV/g for Vdd=3.3V <br>
**Convert to g’s: <br>**
**Acceleration(g)= (Vmeas-Vdd/2) x 1g/620mV** <br>
where Vmeas= output of accelerometer and Vdd=3.3V <br> <br>
For example, if Output=2.05V: <br>
Acceleration(g)= (2.05V-1.65V=400mV) x 1g/620mV=0.645g <br>


#### RTD (motor temperature)- [Adafruit 3290 PT100 RTD](https://www.arrow.com/en/products/3290/adafruit-industries) <br>
Range: -200 to 550 degrees Celsius <br>
Resistance of RTD= 100 ohms + 0.385/degC <br>
To calculate the temperature: <br>
a) Calculate resistance of the RTD <br>
b) Use this value to determine the temperature <br>
If you have the inputs configured in Unipolar mode use this formula: <br>
**RTD= (Code x 5.11kohms)/ (2^24 × 16)**  [click for detailed explanation](#Details-of-Temperature-Calculation) <br>
Where  <br>
RTD= resistance of the Resistive Temperature Device <br>
Code= digital output of AD7124-8 A/D  <br>
5.11kohms= value of the precision resistor connected to the board <br>
24= number of bits of the ADC in the AD7124 <br>
16= gain setting of PGA within the AD7124 <br>
Once you calculate the value of the RTD, substitute into this equation: <br>
**Temp(degC)= (RTD-100)/0.385** <br> <br>
Example: Code=5862504 <br>
a) RTD= (Code x 5.11kohms)/(2^24 × 16)= 111.6 ohms  <br>
b) Temp= (111.6- 100)/0.385= 30.1degC  <br>

#### Pressure Sensor (fan output)- [Sensirion SDP816-125PA](https://www.arrow.com/en/products/sdp816-125pa/sensirion-ag)
Range: -12.5 to 125 Pascal <br> 
Differential Pressure (DP)= (190 x Aout)/Vdd – 38  <br>
where Aout= output voltage of sensor (see datasheet page 4, Section 3.1, [Linear configuration](https://www.sensirion.com/fileadmin/user_upload/customers/sensirion/Dokumente/0_Datasheets/Differential_Pressure/Sensirion_Differential_Pressure_Sensors_SDP8xx_Analog_Datasheet.pdf)) <br>
This particular pressure sensor has an output of 90% of Vdd; for Vdd=3.3V this translates to 3.3 x 0.9= 2.97V. For this measurement we have elected to use the Safari's on-board 2.5V precision reference, so the sensor output needs to be scaled down accordingly. Using Safari's on-board resistive dividers R6A, R6B and R6C we remove jumper JP1 and connect jumper JP2 to attenuate the signal by 2.5/3.3. <br>
So the AD7124 input sees: Vin= Aout x (2.5/3.3) <br>
Where <br>
Aout= output of sensor and <br>
Vin= input to AD7124 after the resistive divider <br>
And the formula used by the Meerkat to calculate pressure is: <br>
Differential Pressure (DP)= 190 x {Vin x (3.3/2.5)}/Vdd – 38  <br>
Since Vdd=3.3V this translates to: <br>
**DP= 190 x Vin/2.5 - 38** <br> <br>

Example: Let Vmeas= 875mV <br>
Then DP= (190 x 0.875V)/3.3V -38= 12.38Pa <br>

--------------------------------------------------
##### Details of Temperature Calculation

Code=(2^N × AIN x Gain)/VREF (page 48 of datasheet, Unipolar mode) <br>
Where Code=digital output of the ADC, N=number of bits of the ADC  <br>
AIN= input voltage and VREF=reference voltage used by the ADC  <br>
For our temperature measurement, input AIN= voltage drop measured across the RTD (let’s call this VRTD),  <br>
and reference voltage VREF=voltage drop measured across the external precision resistor RREF.  <br>
Substituting VRTD for AIN and rearranging we have:  <br>
Code= (2^N × Gain) x VRTD/VREF  <br>
For our test we are putting the same 500uA through both the RTD and the reference resistor. So the ratio  <br>
VRTD/VREF= (RTD x Itest)/( RREF x Itest)= R(RTD)/RREF  <br>
Substituting RTD/RREF for VRTD/VREF we have:  <br>
Code= (2^N × Gain) x RTD/RREF  <br>

Rearranging in terms of RTD:  <br>
RTD= (Code x RREF)/ (2^N × Gain)
Since we know the values of RREF (5.11kohms), N(24 bit ADC) and Gain(16), by reading the Code we can solve for RTD:  <br>
RTD= (Code x 5.11kohms)/ (224 × 16)  <br>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Theory-of-Operation)
### [Next- Appendix](https://github.com/ArrowElectronics/arrow-safari/wiki/Appendix)
### [Previous- Running the Demonstration](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)
### [Return to Demo Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-Demo-User-Guide)



1. [Description of data flow](#description-of-data-flow)
2. [Connecting to the Demo Kit](#connecting-to-the-demo-kit)
3. [Connecting the Demo Kit to WiFi](#connecting-the-demo-kit-to-wifi)
4. [Connecting the PC to Arrow Connect](#connecting-the-pc-to-arrow-connect)
5. [Run the Demo](#run-the-demo)
6. [Understanding the Data](#understanding-the-data)
## 5.1	Description of data flow-
As mentioned previously there are 2 ways in which data can be sent from the Safari board to the user’s PC. One uses WiFi for the temperature and pressure data and the serial cable for the accelerometer data. This is useful for example if someone would like to view temperature and pressure data remotely. The other method uses the serial cable for all data.
### 5.1.1	Using WiFi and the Serial cable
When you first start up the GUI it goes through these steps:
1.	Checks laptop system time, writes value to MCU (Meerkat)
2.	Reads WiFi MAC address from Meerkat
3.	This is then converted into a device name and device UID (unique identifier).
4.	The GUI will search Arrow Connect for the UID of your particular demo unit. It will then establish an MQTT connection between the User’s PC and Arrow Connect.
5.	The GUI then checks that the Meerkat ‘s WiFi network connection is operational.  If it is working, the user’s PC will display a message that it is up and running.
6.	User can then view the data on the GUI.

### 5.1.2	Using the Serial cable only
1.	GUI checks for WiFi connection between Meerkat and the cloud. 
2.	As a result of no WiFi connection, all sensor data is sent serially over the UART-to-USB connection.  

5.1.3	Accelerometer goes directly across UART serial connection to PC
5.1.4	RTD and Pressure Sensor goes across WiFi to Arrow Connect, back to user’s PC 
5.1.5	If there is no WiFi, all sensor data goes across serial connection

5.2	Demo Channels setup- configuration settings
<INSERT A TABLE HERE>
5.3	Demo Sensor Conversion Formulas
This describes the conversion from V to g’s, degC, Pa
5.3.1	Accelerometer
5.3.2	RTD
5.3.3	Pressure Sensor

### [Next- Technical Specifications](https://github.com/ArrowElectronics/arrow-safari/wiki/Technical-Specifications)


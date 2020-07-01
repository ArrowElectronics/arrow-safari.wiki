#### This section describes how to run the Safari demo GUI on a PC. To do so requires that the user has downloaded the executable file 'safari.exe' to their machine per these [instructions](https://github.com/ArrowElectronics/arrow-safari/wiki/FAE-Demo-Software). If you encounter problems please refer to the Troubleshooting section in the Appendix. 

1. [Initial Setup](#initial-setup)
2. [Connecting to the Demo Kit](#connecting-to-the-demo-kit)
3. [Run the Demo](#run-the-demo)
4. [Understanding the Data](#understanding-the-data)

## Initial Setup
1. Connect the included USB cable between the microUSB port on the red FTDI board and any available port on your PC. 
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/USB.jpeg" width="500" />
   </p>
<p>

2. Make sure the microSD card is fully inserted into the Meerkat board.
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/SD_card.JPG" width="500" />
   </p>
<p>
3. Connect the power cord and power up the Safari demo kit. Check that all 4 of the colored LEDs located near the top right of the Safari board are lit. <p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Power_LEDs.jpeg"/>
   </p>

4. Wait approximately 15 seconds for the demo kit to fully power up. Check that the larger round LED located on the left side of the NXP Motor Control board is glowing blue-green.
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/motor_on.JPG" width="600" />
   </p>
<p>

5. Launch Safari GUI software by clicking on file 'safari.exe'. 
**Note: it can take up to a minute for this to open.**
</p>
Note: Windows' firewall may give you an error message.If this happens, click on 'More Info':
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/windows_protect.JPG" width="600" />
   </p>
<p>
Then click 'Run anyway':
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/run_anyway.JPG" width="600" />
   </p>
<p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-FAE-Demo)

## Connecting to the Demo Kit
1. Launch Safari GUI software by clicking on file 'safari.exe'. 
**Note: it can take up to a minute for this to open.**
</p>
Note: Windows' firewall may give you an error message.If this happens, click on 'More Info':
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/windows_protect.JPG" width="600" />
   </p>
<p>
Then click 'Run anyway':
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/run_anyway.JPG" width="600" />
   </p>
<p>

2. In the Serial Connection section of the Setup tab in the GUI, click on 'Refresh' then use the drop-down menu to select the appropriate serial port and click the connect button. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Serial_port_disconnected.JPG"/>
   </p>

3. Wait approximately 10 seconds for the connection to complete as indicated by the word 'Connected':
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Serial_port_connected.JPG"/>
   </p>

4. Navigate to the Safari Data tab in the GUI
5. Click the Start Demo button
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Start_demo.JPG"/>
      </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-FAE-Demo)


## Run the Demo
1. Navigate to the Safari Data tab in the GUI
2. Click the Start Demo button in the Safari section of the GUI
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari_Start.PNG"/>
      </p>
 
3. Click the Stop Demo button to stop the demo
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari_Stop.PNG"/>
      </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)
 
## Understanding the Data
1. Navigate to the Safari Data tab in the GUI to view the data
2. The Data Streaming Method indicates how the GUI software is receiving the data. This field will either indicate “Cloud” if data is being received from Arrow Connect via MQTT or “Serial” if data is being received via the serial port connection to the demo kit or “None” if no data is currently being received.
   1. None
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Streaming_None.PNG"/>
      </p>
 
   2. Cloud
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Cloud_Streaming.PNG"/>
      </p>
 
   3. Serial
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Cloud_Streaming.PNG"/>
      </p>
 
3. When the Data Format radio button at the bottom Safari Data tab is set to Raw:
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Raw.PNG"/>
      </p>
 
   1. The top subplot, Channel 0 Voltage, shows the raw voltage from channel 0 of the AD7124 (accelerometer). Note the X-axis is sample number and the Y-axis is Voltage. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_0_Voltage.PNG"/>
      </p>
 
   2. The next subplot, Channel 4 Voltage, shows the raw voltage from channel 4 of the AD7124 (temperature sensor). Note when the demo kit receives data via the cloud, the X-axis is time in the format MM:SS.ms; when the demo kit receives data via serial, the X-axis is sample number. The Y-axis is Voltage regardless of how data is received. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_4_Voltage.PNG"/>
      </p>
 
   3. The bottom subplot, Channel 6 Voltage, shows the raw voltage from channel 6 of the AD7124 (pressure sensor). Note when the demo kit receives data via the cloud, the X-axis is time in the format MM:SS.ms; when the demo kit receives data via serial, the X-axis is sample number. The Y-axis is Voltage regardless of how data is received. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_6_Voltage.PNG"/>
      </p>
 
4. When the Data Format radio button at the bottom Safari Data tab is set to Converted:
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Converted.PNG"/>
      </p>
 
   1. The top subplot, Accelerometer, shows the reading from the accelerometer. Note the X-axis is sample number and the Y-axis is acceleration measured in G’s. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Accelerometer_Data.PNG"/>
      </p>
 
   2. The next subplot, Temperature, shows the reading from the temperature sensor. Note when the demo kit receives data via the cloud, the X-axis is time in the format MM:SS.ms; when the demo kit receives data via serial, the X-axis is sample number. The Y-axis is temperature measured in degrees Celsius regardless of how data is received. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Temperature_Data.PNG"/>
      </p>
 
   3. The bottom subplot, Pressure, shows the reading from the pressure sensor. Note when the demo kit receives data via the cloud, the X-axis is time in the format MM:SS.ms; when the demo kit receives data via serial, the X-axis is sample number. The Y-axis is pressure measured in Pascals regardless of how data is received. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Pressure_Data.PNG"/>
      </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-FAE-Demo)
### [Next- FAE Demo Theory of Operation](https://github.com/ArrowElectronics/arrow-safari/wiki/FAE-Demo-Theory-of-Operation)
### [Previous- Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/FAE-Demo-Software)
### [Return to Demo Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-FAE-Demo)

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


5. On your PC running Windows 10 open up Device Manager. Look under 'Ports' and make a note of which COM port the Meerkat is connected to. If there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Device_Mgr_Ports.JPG"/>
   </p>

## Run the Demo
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

## Understanding the Data
1. The 3 plots show vibration of the motor, temperature of the motor, and pressure from the fan in that sequence.  

2. The Data Streaming Method will say “Serial” if data is being received via the serial port connection to the demo kit or “None” if no data is currently being received. </p>
   a. Serial
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/streaming_serial.JPG"/>
      </p>
   b. None
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/streaming_none.JPG"/>
      </p>
 
3. Default setting for all plots is to display the sensor outputs after they have been converted from volts. This is done by the Meerkat board using formulas which have been taken from the datasheets and stored in files.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Converted.PNG"/>
      </p>
 
   a. The top plot shows the reading from the accelerometer which is mounted to the motor. The Y-axis is acceleration measured in G’s and the X-axis corresponds to the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Accelerometer_Data.PNG"/>
      </p>
 
   b. The next plot shows the reading from the temperature sensor which is taped to the motor. The Y-axis is temperature measured in degrees Celsius and the X-axis again corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Temperature_Data.PNG"/>
      </p>

   c. The third plot displays the output of the pressure sensor which is mounted to the fan shroud. The Y-axis is pressure measured in Pascals and X-axis indicates the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Pressure_Data.PNG"/>
      </p>
 
4. When the Data Format radio button at the bottom Safari Data tab is set to Raw the actual voltages output from the sensors are displayed.
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Raw.PNG"/>
      </p>
 
   a. The top plot, Channel 0 Voltage, shows the raw voltage from the accelerometer as measured on channel 0 of the AD7124. Y-axis is Voltage and X-axis is sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_0_Voltage.PNG"/>
      </p>
 
   b. The second plot, Channel 4 Voltage, shows the raw voltage from the temperature probe as measured on channel 4 of the AD7124. The Y-axis is Voltage and X-axis corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_4_Voltage.PNG"/>
      </p>

   c. The third plot, Channel 6 Voltage, shows the raw voltage from the pressure sensor as measured on channel 6 of the AD7124. The Y-axis is Voltage and X-axis corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_6_Voltage.PNG"/>
      </p>


4. When you are finished with the demo just click the Stop Demo button and close out the GUI by clicking the 'X' in the top right corner.
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Stop_demo.JPG"/>
      </p>



### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-FAE-Demo)
### [Next- FAE Demo Theory of Operation](https://github.com/ArrowElectronics/arrow-safari/wiki/FAE-Demo-Theory-of-Operation)
### [Previous- Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/FAE-Demo-Software)
### [Return to Demo Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-FAE-Demo)

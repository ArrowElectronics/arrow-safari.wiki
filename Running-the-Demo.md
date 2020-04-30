### This section describes how to run the Safari demo software. If you encounter problems please refer to the Troubleshooting section in the Appendix. 

1. [Initial Setup](#initial-setup)
2. [Connecting PC to the Demo Kit](#connecting-PC-to-the-demo-kit)
3. [Run the Demo](#run-the-demo)
4. [Understanding the Data](#understanding-the-data)

## Initial Setup
1. First the kit components must be connected together. Click on link [Assembling the Kit](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-Kit#assembling-the-kit) and follow the instructions if you haven't already done this.
2. Connect the 12V power supply to the Meerkat board. Alternatively you can power from your PC by connect a USB cable from the Meerkat to a second USB port on your PC.
3. Wait approximately 15 seconds for the Meerkat to fully boot.
4. Launch Safari GUI software by clicking on file 'safari.exe'. 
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

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)

## Connecting PC to the Demo Kit
1. Connect the USB-to-UART cable between connector J3 on the Meerkat board and any available port on your PC.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg"/>
   </p>
2. On your PC running Windows 10 open up Device Manager. Look under 'Ports' to see which COM port the Meerkat is connected to. Note: if there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Device_Mgr_Ports.JPG"/>
   </p>
3. In the Serial Connection section of the Setup tab in the GUI, click on 'Refresh' then use the drop-down menu to select the appropriate serial port and click the connect button. 
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Serial_port_disconnected.JPG"/>
   </p>

4. Wait approximately 10 seconds for the connection to complete
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Serial_port_connected.JPG"/>
   </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)


## Run the Demo
1. Navigate to the Safari Data tab in the GUI
2. Click the Start Demo button
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Start_demo.JPG"/>
      </p>
3. You should see something similar to this depending on how you move the accelerometer. In this particular plot the accelerometer and temperature sensor are mounted to a motor.
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Demo_plots.JPG"/>
      </p> 

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)
 
## Understanding the Data
1. Navigate to the Safari Data tab in the GUI to view the data
2. The Data Streaming Method will say “Serial” if data is being received via the serial port connection to the demo kit or “None” if no data is currently being received. </p>
   a. Serial
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/streaming_serial.JPG"/>
      </p>
   b. None
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/streaming_none.JPG"/>
      </p>
 
3. Default setting for both plots is to display the sensor outputs after they have been converted from volts. This is done by the Meerkat board using formulas which have been taken from the datasheets and stored in files.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Converted.PNG"/>
      </p>
 
   a. The top plot shows the reading from the accelerometer. The Y-axis is acceleration measured in G’s and the X-axis corresponds to the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Accelerometer_Data.PNG"/>
      </p>
 
   b. The next plot shows the reading from the temperature sensor. The Y-axis is temperature measured in degrees Celsius and the X-axis again corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Temperature_Data.PNG"/>
      </p>

   c. The third plot labeled 'Pressure' is not used in the Customer Demo. 

4. When the Data Format radio button at the bottom Safari Data tab is set to Raw the actual voltages output from the sensors are displayed.
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Raw.PNG"/>
      </p>
 
   a. The top plot, Channel 0 Voltage, shows the raw voltage from the accelerometer as measured on channel 0 of the AD7124. Y-axis is Voltage and X-axis is sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_0_Voltage.PNG"/>
      </p>
 
   b. The next plot, Channel 4 Voltage, shows the raw voltage from the temperature probe as measured on channel 4 of the AD7124. The Y-axis is Voltage and X-axis corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_4_Voltage.PNG"/>
      </p>
 
   c. The bottom plot labeled 'Pressure' is not used in the Customer Demo.

 
 
   3. The bottom subplot, Pressure, shows the reading from the pressure sensor. Note when the demo kit receives data via the cloud, the X-axis is time in the format MM:SS.ms; when the demo kit receives data via serial, the X-axis is sample number. The Y-axis is pressure measured in Pascals regardless of how data is received. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Pressure_Data.PNG"/>
      </p>

4. When you are finished with the demo just click the Stop Demo button and close out the GUI by clicking the 'X' in the top right corner.
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Stop_demo.JPG"/>
      </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)
### [Next-Theory of Operation](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Theory-of-Operation)
### [Previous- Demo Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/Demo-Software-Installation)
### [Return to Demo Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-FAE-Demo)

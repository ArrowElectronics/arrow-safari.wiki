### This section describes how to run the Safari demo using the executable program running on a PC. If you encounter problems please refer to the Troubleshooting section in the Appendix. 

1. [Initial Setup](#initial-setup)
2. [Making the Connection](#making-the-connection)
3. [Run the Demo](#run-the-demo)
4. [Understanding the Data](#understanding-the-data)

## Initial Setup
First the kit components must be connected together and software downloaded. If you have not already done this, click on these links [Demo Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/Demo-Software-Installation) and [Assembling the Hardware](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Hardware#assembling-the-hardware) and follow the instructions.

## Making the Connection
1. Connect the USB-to-UART cable between connector J3 on the Meerkat board and any available port on your PC.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg"/>
   </p>

2. Set jumpers on top of Safari board as follows (see picture below):

|Jumper|Settings| Description
-------|--------|-------------
|JP1|off|enables 30.9k resistor R6A for resistive divider on input IN6
|JP2|on|enables 100k resistor R6B for resistive divider on input IN6
|JP3|off|enables 30.9k resistor R6A for resistive divider on input IN7
|JP4|on|enables 100k resistor R6B for resistive divider on input IN7
|JP5|across pins 1-2|enables positive output (2.5V) from precision voltage reference U5
|JP6|across pins 3-4|enables negative output (GND) from precision voltage reference U5

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/test_jumpers.PNG"/>
   </p>

3. Connect the 12V power supply to the Meerkat board. Wait approximately 15 seconds for the Meerkat to fully boot.

4. On your PC running Windows 10 open up Device Manager. Look under 'Ports' and make a note of which COM port the Meerkat is connected to. If there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.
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
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/start_demo.JPG"/>
      </p>
6. You should see something similar to this. depending on how you move the accelerometer. In this particular plot the accelerometer and temperature sensor are mounted to a motor.
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Demo_plots.JPG"/>
      </p> 

Note: If you are not seeing these plots go to the [Troubleshooting](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Troubleshooting) section.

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
 
   a. The top plot shows the reading from the accelerometer. The Y-axis is acceleration measured in g’s and the X-axis corresponds to the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/accelerometer_plot.JPG"/>
      </p>
 
   b. The next plot shows the reading from the temperature sensor. The Y-axis is temperature measured in degrees Celsius and the X-axis again corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/temperature_plot.JPG"/>
      </p>

   c. The third plot shows the reading from the pressure sensor. The Y-axis is pressure measured in Pascals and the X-axis corresponds to the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/pressure_plot.JPG"/>
      </p>
 

4. When the Data Format radio button at the bottom Safari Data tab is set to Raw the actual voltages output from the sensors are displayed.
    <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Data_Format_Raw.PNG"/>
      </p>
 
   a. The first plot, Channel 0 Voltage, shows the raw voltage from the accelerometer as measured on channel 0 of the AD7124. Y-axis is Voltage and X-axis is sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_0_Voltage.JPG"/>
      </p>
 
   b. The second plot, Channel 4 Voltage, shows the raw voltage from the temperature probe as measured on channel 4 of the AD7124. The Y-axis is Voltage and X-axis corresponds to sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_4_Voltage.JPG"/>
      </p>

   c. The third plot, Channel 6 Voltage, shows the raw voltage from the pressure sensor as measured on channel 6 of the AD7124. The Y-axis is Voltage and the X-axis corresponds to the sample number. The annotation to the right of the plot shows the maximum, mean, and minimum values for the data currently displayed by the plot as well as the last value received. The value of any point on the plot can also be seen by hovering over the desired point.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Channel_6_Voltage.JPG"/>
      </p>
 

4. When you are finished with the demo just click the Stop Demo button and close out the GUI by clicking the 'X' in the top right corner.
<p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/stop_demo.JPG"/>
      </p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demo)

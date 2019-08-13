### This section describes how to run the Safari demo software. If you encounter problems please refer to the Troubleshooting section in the Appendix. 

1. [Initial Setup](#initial-setup)
2. [Connecting to the Demo Kit](#connecting-to-the-demo-kit)
3. [Connecting the Demo Kit to WiFi](#connecting-the-demo-kit-to-wifi)
4. [Connecting the PC to Arrow Connect](#connecting-the-pc-to-arrow-connect)
5. [Run the Demo](#run-the-demo)
6. [Understanding the Data](#understanding-the-data)

## Initial Setup
1. Connect the included USB cable between the microUSB port on the red FTDI board and any available port on your PC.
</p>
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/USB.jpeg" width="500" />
   </p>
<p>

2. Connect the power cord and power up the Safari demo kit
3. Wait approximately 15 seconds for the demo kit to fully power up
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
5. Connect your laptop to any network without restricted ports, preferably a hotspot from a mobile device. If there is no suitable Wi-Fi network, the demo will still function. However, the data will only be sent across the serial connection and not to the cloud. See section 7.6.b for more details.
</p>

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)

## Connecting to the Demo Kit
1. In the Serial section of the Setup tab in the GUI, select the appropriate serial port and click the connect button. (Note: look under Ports using Device Manager on your PC to identify)
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Serial_Connect.PNG"/>
   </p>

2. Wait approximately 10 seconds for the connection to complete
3. Selected File-> Reboot. 
4. On the Safari board push the MCU Reset button located on the edge adjacent to the low-speed 40-pin connector.
5. Wait approximately 15 seconds for the demo kit to fully power up.

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)

## Connecting the Demo Kit to WiFi
Note: Current application for running remotely uses Arrow Connect which is now accepting no new developers. Recommend running locally on user PC only. Skip to section [Run the Demo](#run-the-demo)
</p> 
Note: This demo can be run in one of two modes- either with or without a WiFi connection. To use the WiFi connection continue reading. If not skip to [Run the Demo](#run-the-demo). Your laptop will automatically connect to Arrow Connect using credentials read from the demo kit during step 2.
1. The demo kit will attempt to connect to the last Wi-Fi network it used.
2. If the demo kit successfully connects to a network, the Status field in the Wi-Fi section will update to "Connected", and the SSID and IP Address fields will show the current network settings
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/AC_Connected.PNG"/>
   </p>

3. If you would like to change the current network, click the Change button. If the current network is correct, skip to step 7.4.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Change.PNG"/>
   </p>
 
4. If the demo kit cannot connect to a network or the Change button was clicked (step 7.3.3 above), the GUI will prompt for the SSID and Password of the desired network.

   1. Demo kit could not connect to Wi-Fi
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Disconnected.PNG"/>
      </p>
 

   2. Change button clicked
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Clear.PNG"/>
      </p>
 
5. Enter the SSID and Password of the network for the demo kit to connect to. This should be the same network used in step 7.1.4 above.
    <p align="center"><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Settings_Filled.PNG"/></p>

   1. To disconnect from the current network or to clear out any previous Wi-Fi connections, simply leave BOTH the SSID and Password fields blank
    <p align="center">
       <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Settings.PNG"/>
       </p>
  
6. Click the Connect button.
    <p align="center">
    <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Connect.PNG"/>
    </p>

   1. The demo kit will now attempt to connect to the specified network. In some cases, it may be necessary to reboot the Safari board in order to complete the Wi-Fi connection. If this is needed, the GUI will prompt the user to reset the device with a pop-up dialog box. If this happens, click Ok in the dialog box and then select File-> Reboot, then press the reset button on the Safari board. The reset button is located at the top left corner of the board near pin 1 of connector J7 and is labeled “MCU RST”. Finally, Wait approximately 15 seconds for the demo kit to fully power up.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Wifi_Error.PNG"/>
      </p>

   2. If a Wi-Fi connection cannot be made on the demo kit, sensor data will be sent across the serial connection instead of to the cloud.

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)

## Connecting the PC to Arrow Connect
1. This demo can be run in one of two modes- either with or without a WiFi connection. To use the WiFi connection continue reading. If not skip to [Run the Demo](#run-the-demo). Your laptop will automatically connect to Arrow Connect using credentials read from the demo kit during step 2.
</p>
   a. If the connection to Arrow Connect is successful, the Status field in the Arrow Connect section will indicate Connected and the Device Name and Device HID fields will update with values matching the demo kit.
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/AC_Connected.PNG"/>
      </p>
 
   b. If the connection to Arrow Connect is unsuccessful, the status field will indicate Disconnected. The most likely cause of this is that the network with restricted ports in step 7.1.4. Close the GUI, relaunch, and start again from step 7.1.1
   <p align="center">
      <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/AC_Disconnected.PNG"/>
      </p>
 
If problems still persist, please refer to the Troubleshooting section in the appendix.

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

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-the-Demonstration)
### [Next-Theory of Operation](https://github.com/ArrowElectronics/arrow-safari/wiki/Theory-of-Operation)
### [Previous- Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/Software-Installation)
### [Return to Demo Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Arrow-Safari-Demo-User-Guide)

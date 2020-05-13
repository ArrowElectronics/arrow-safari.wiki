### Note: this section needs to be redone to eliminate WiFi and cloud / ArrowConnect references as well as references to the pressure sensor which is not installed in the customer demo (just in the FAE demo).
1. [There is no WiFi network available](#1)
2. [I get an error message telling me WiFi is not connected and instructing me to reboot. However, I don’t want to use WiFi.](#2)
3. [When I click on the ‘safari.exe’ file I get an error message saying Windows protected my PC](#3)
4. [The PC and demo kit are connected to Wi-Fi but there doesn’t appear to be any data received from the cloud](#4)
5. [I only see accelerometer Data](#5)
6. [I only see temperature and pressure sensor data](#6)
7. [The setup process has been completed but the demo isn’t working as expected](#7)
8. [Demo doesn’t work and all 4 Safari LEDs and the blue/green Kinetis LED are lit up](#8)
9. [The GUI doesn’t show any serial devices or COM ports](#9)
10. [The GUI shows the Data Streaming Method as Cloud or Serial but no data appears](#10)
11. [When you run the GUI the motor doesn’t spin](#11)
12. [Motor doesn’t spin and the blue/green LED on Kinetis board is not lit up](#12)
13. [Motor doesn’t spin and blue/green LED on Kinetis is lit up](#13)
14. [Motor control board spins motor when button SW2 on the Kinetis board is pushed; however the GUI will not start the motor.](#14)
15. [Motor control board does not spin motor, even after pushing button SW2 several times; however, the blue/green LED _is_ lit up](#15)

#### 1 
Problem: There is no WiFi network available </p>
Solution: Proceed running the demo without connecting to Wi-Fi. All the data will be received using the serial connection and can be viewed on the User’s PC.
#### 2  
Problem: I get an error message telling me WiFi is not connected and instructing me to reboot. However, I don’t want to use WiFi. </p>
Solution: Ignore error message; demo will run locally on User’s PC
#### 3 
Problem: When I click on the ‘safari.exe’ file I get an error message saying Windows protected my PC </p>
Solution: Click on the ‘More info’ link, then click ‘Run Anyway’
#### 4 
Problem: The PC and demo kit are connected to Wi-Fi but there doesn’t appear to be any data received from the cloud </p>
Solution: The port used for MQTT (1883) is most likely blocked/restricted on the network preventing data from being sent from the demo kit as well as data being received from Arrow Connect. Try using a different Wi-Fi network.
#### 5 
Problem: I only see accelerometer Data </p>
Solution: Data from Arrow Connect is not being received by your laptop. This is most likely due to a blocked or disconnected WiFi connection. 
To fix try one of these two methods:
1.	Disconnect Meerkat from WiFi by clicking the ‘change’ button in the GUI. See Section 7.4 step 5a for details. 
2.	Connect your laptop to an unblocked network to allow for the transmission of MQTT data. 

### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Troubleshooting)

#### 6 
Problem: I only see temperature and pressure sensor data </p>
Solution: The serial cable between the User’s PC and the Meerkat has been disconnected. Temperature and pressure data is sent to the cloud and then to the user’s PC; accelerometer data is only sent across the serial cable. 
#### 7 
Problem: The setup process has been completed but the demo isn’t working as expected </p>
Solution: Check that all 4 LEDs on the Safari board are lit up. Check also that the blue/green LED on the Kinetis MCU board (bottom board) is lit. If one or more is unlit one of the power sources is out. Use DVM along with schematics to locate problem. 
#### 8 
Problem: Demo doesn’t work and all 4 Safari LEDs and the blue/green Kinetis LED are lit up  </p>
Solution: Close the GUI software and power off the demo kit by unplugging the line cord. Wait approximately 30 seconds, plug back in and restart the demo.
#### 9 
Problem: The GUI doesn’t show any serial devices or COM ports  </p>
Solution: Check the Device Manager on your PC to see if the serial device is present. If it is not, unplug the serial cable and plug it into a different USB port if possible. If the serial device is present in the Device Manager, close and relaunch the GUI.
#### 10 
Problem: The GUI shows the Data Streaming Method as Cloud or Serial but no data appears  </p>
Solution: There is most likely a problem communicating with the Safari mezzanine card. Close the GUI software and power off the demo kit. Wait approximately 30 seconds and then restart the demo.

### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Troubleshooting)

#### 11 
Problem: When I run the GUI the motor doesn’t spin  </p>
Solution: Check Kinetis MCU board (bottom board) to see if the blue/green LED is lit up.
#### 12 
Problem: Motor doesn’t spin and the blue/green LED on Kinetis board is _not_ lit up </p>
Solution: Board is not receiving power. Check that the power barrel jack is fully inserted into the motor driver board. You should feel a slight ‘click’ followed by a solid click when it is fully inserted, even though part of the connector is still protruding.
#### 13 
Problem: Motor doesn’t spin and blue/green LED on Kinetis _is_ lit up </p>
Solution: Check for standalone operation by clicking the small pushbutton SW2 on the corner of the board a few times and see if the motor starts spinning. If not the Kinetis MCU board may need to be reprogrammed. 
#### 14 
Problem: Motor control board spins motor when button SW2 on the Kinetis board is pushed; however the GUI will not start the motor </p>
Solution: The control signal from the Meerkat is not reaching the Kinetis. Check that the 2 wires connecting the Meerkat to the Kinetis board are connected.
#### 15 
Problem: Motor control board does not spin motor, even after pushing button SW2 several times; however, the blue/green LED _is_ lit up  </p>
Solution: Board is receiving power but there is something wrong with the control instructions from the Kinetis MCU to the motor control board. Contact ESC for help. You may be able to reprogram the Kinetis board using downloadable files. 

### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Troubleshooting)
### [Next- FAQ](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-FAQ)
### [Previous- Links](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Links)
### [Return to Appendix Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Appendix)
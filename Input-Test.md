The Safari board's 16 inputs IN0-IN15 can be quickly tested by using the program 'safari_test.exe' found on the [Code](https://github.com/ArrowElectronics/arrow-safari) page of this Wiki. To do this you simply run this test, apply a known voltage to each of the inputs and read the outputs on the screen.
When running in test mode the voltages present on all 16 inputs are displayed and updated sequentially. 
Voltage displayed for inputs IN0-IN5 and IN8-IN13 should all be 2.5V. Voltage displayed for inputs IN6 and IN7 should both be 1.894V 

## Instructions
1. Before running in Test mode, make sure boards are set as follows per instructions given in the [Board Preparation and Assembly](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Hardware#board-preparation-and-assembly) section and software program labeled 'safari_test.exe' is downloaded per the [Demo Software Installation](https://github.com/ArrowElectronics/arrow-safari/wiki/Demo-Software-Installation) section of this wiki. 

2. Connect one end of the UART-to-USB cable to any available port on your PC. Connect the other end to these 3 pins as follows:
Black wire/GND to pin 'B'
Yellow wire/RXD to pin 'W'
Orange wire/TXD to pin 'G'
Leave the Red/VCC wire unconnected as it is not needed
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg"/>
   </p>

3. Connect the 12V power supply to the Meerkat board.

4. Wait approximately 15 seconds for the Meerkat to fully boot.

5. On your PC running Windows 10 open up Device Manager. Look under 'Ports' and make a note of which COM port the Meerkat is connected to. If there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Device_Mgr_Ports.JPG"/>
   </p>

## Run the Test
1. On your PC click on file 'safari_test.exe'. 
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
6. A window will open (Note: it can take up to a minute for this to happen). Select the COM port corresponding to this demo and click 'Connect'.

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_test_disconnected.JPG"/>
   </p>

7. Once you see the message 'Connected' go ahead and click on 'Start Test':
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_test_connected.JPG"/>
   </p>


For details on the registers see On-Chip Registers starting on page 78 of the AD7124-8 datasheet. 

## Troubleshooting
Q: The screen says I am connected to the COM port but when I hit 'Start Test' nothing happens </p>

A: Check that microSD card is properly inserted into the Meerkat board. If not, stop test, disconnect from COM port, exit out of 'safari_text.exe' GUI, unplug Meerkat from power supply. Insert microSD card, plug p/s back in, start up safari.exe, reconnect to COM port and rerun test. 

### [Next- Connect Sensors](https://github.com/ArrowElectronics/arrow-safari/wiki/Connect-Sensors)

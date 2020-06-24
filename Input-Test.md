{ADD PICTURE OF TERMINAL WINDOW WITH CHANNEL OUTPUTS}

The Safari board's 16 inputs IN0-IN15 can be quickly tested by using the program 'safari_test.exe' found on the [Code](https://github.com/ArrowElectronics/arrow-safari) page of this Wiki. 
Before running in Test mode, make sure jumpers are set as follows: 
JP1 and JP3 off, JP2 and JP4 on;
Jumper for JP5 is across pins 1-2 and jumper for JP6 is across pins 3-4 to enable the on-board precision voltage reference for the ADC. 

|Jumper|Settings| Description
-------|--------|-------------
|JP1|off|bypasses 32k resistor R6A when on
|JP2|on|enables resistive divider on input IN6
|JP3|off|bypasses 32k resistor R7A when on
|JP4|on|enables resistive divider on input IN7
|JP5|across pins 1-2|enables positive output (2.5V) from precision voltage reference
|JP6|across pins 3-4|enables negative output (GND) from precision voltage reference

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/test_jumpers.PNG"/>
   </p>

When running in test mode the voltages present on all 16 inputs are displayed and updated sequentially. Voltage displayed for inputs IN0-IN5 and IN8-IN13 should all be 2.5V. Voltage displayed for inputs IN6 and IN7 should both be 1.894V 
For details on the registers see On-Chip Registers starting on page 78 of the AD7124-8 datasheet. 

## Troubleshooting
Q: The screen says I am connected to the COM port but when I hit 'Start Test' nothing happens </p>

A: Check that microSD card is properly inserted into the Meerkat board. If not, stop test, disconnect from COM port, exit out of 'safari_text.exe' GUI, unplug Meerkat from power supply. Insert microSD card, plug p/s back in, start up safari.exe, reconnect to COM port and rerun test. 

### [Next- Connect Sensors](https://github.com/ArrowElectronics/arrow-safari/wiki/Connect-Sensors)

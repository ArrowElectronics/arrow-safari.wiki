The Safari board's 16 inputs IN0-IN15 can be quickly tested by using the program 'safari_test.exe'. 
Before running in Test mode, make sure jumpers are set as follows: 
JP1 and JP3 on, JP2 and JP4 off;
Jumper for JP5 is across pins 2-3 and jumper for JP6 is across pins 1-2 to allow access to IN14 and IN15 inputs 

Connect a 2.5V precision voltage between input pins REFIN1+ and AVdd.

When running in test mode the voltages on all 16 inputs are displayed simultaneously. 
For details on the registers see On-Chip Registers starting on page 78 of the AD7124-8 datasheet. 

## Troubleshooting
Q: The screen says I am connected to the COM port but when I hit 'Start Test' nothing happens </p>

A: Check that microSD card is properly inserted into the Meerkat board. If not, stop test, disconnect from COM port, exit out of 'safari_text.exe' GUI, unplug Meerkat from power supply. Insert microSD card, plug p/s back in, start up safari.exe, reconnect to COM port and rerun test. 
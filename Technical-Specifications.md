Safari is compatible with the [96Boards Mezzanine Specifications](https://github.com/96boards/documentation/blob/master/mezzanine/files/mezzanine-design-guidelines.pdf)


Parameter	Typical	Comments
VDD	5V	Supplied by 96Board on pin 37 of low-speed connector J7
IOVDD	1.8V	Supplied by 96Board on pin 35 of low-speed connector J7
INPUTS		
Input voltage range (Note 1)	Each input 
(Note 2)	0-3.3V	Gain=1, input buffers disabled; or Gain > 1, buffers enabled or disabled
		0.1-3.2V	Gain=1, input buffers enabled
	Inputs AIN6 and AIN7 only, jumpers JP2 and JP4 installed (Note 3)	0-4.35V	Gain=1, input buffers disabled; or Gain > 1, buffers enabled or disabled
		0.1-4.25V	Gain=1, input buffers enabled
Input Filter Bandwidth	Single-ended inputs 
(Note 4)	15.9kHz	Inputs AIN0-AIN1, AIN4-AIN5, AIN8-AIN13
		See Note 5	Inputs AIN2, AIN3
		497Hz	Inputs AIN6, AIN7 (Note 6)
		657Hz	Inputs AIN6, AIN7 (Note 7)
	Differential inputs		Inputs AIN0-AIN1, AIN4-AIN5, AIN8-AIN13 (Note 8)
		See Note 5	Inputs AIN2, AIN3
		See Note 9	Inputs AIN6, AIN7
ADC Voltage Reference Sources
(Note 10)	REF1	0-3.3V	External voltage reference can be applied to these inputs
	REF2 
	2.5V	Using on-board precision voltage reference (Note 11)
		0-3.3V	Using external voltage reference (Note 11)
			
			
			
			
			
			
			
			
			



VCC: 5V from 96Boards provided to low-speed connector per 96Boards CE specification.
LPF on each input (except for AIN2, AIN3, AIN6, AIN7) consisting of 1kohm and 0.01uF. Single-pole, -20dB/decade, BW=1/(2 x pi x 1kohm x 0.01uF)= 15.9kHz. 
Inputs AIN2 and AIN3 the 1kohm resistor is replaced with a zero ohms jumper and the capacitor is not populated. The reason for this is to allow these to be used to deliver the ADC’s internal current sources to the RTD without incurring a voltage drop which would become a headroom issue. 
Inputs AIN6 and AIN7 have a resistive divider network consisting of R6A/R6B and R7A/R7B which are enabled via jumpers JP2 and JP4. This attenuates the inputs by a ratio of 2.5/3.3, converting the 0-3.3V accelerometer output to 0-2.5V. The reason for this is so the ADR4525 on-board precision 2.5V voltage reference can be used as a reference for the AD7124.  In this configuration there is a ?kHz LPF on each input consisting of R6A/R6B/CF6 and R7A/R7B/CF7. 

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Technical-Specifications)
### [Next- Schematics](https://github.com/ArrowElectronics/arrow-safari/blob/master/Safari_schematics_v1.1.pdf)
### [Previous- Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#table-of-contents)
### [Return to Home Page](https://github.com/ArrowElectronics/arrow-safari/wiki)

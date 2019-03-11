Safari is compatible with the [96Boards Mezzanine Specifications](https://github.com/96boards/documentation/blob/master/mezzanine/files/mezzanine-design-guidelines.pdf)

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/table.JPG"/>
   </p>
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/footnotes.JPG"/>
   </p>




VCC: 5V from 96Boards provided to low-speed connector per 96Boards CE specification.
LPF on each input (except for AIN2, AIN3, AIN6, AIN7) consisting of 1kohm and 0.01uF. Single-pole, -20dB/decade, BW=1/(2 x pi x 1kohm x 0.01uF)= 15.9kHz. 
Inputs AIN2 and AIN3 the 1kohm resistor is replaced with a zero ohms jumper and the capacitor is not populated. The reason for this is to allow these to be used to deliver the ADC’s internal current sources to the RTD without incurring a voltage drop which would become a headroom issue. 
Inputs AIN6 and AIN7 have a resistive divider network consisting of R6A/R6B and R7A/R7B which are enabled via jumpers JP2 and JP4. This attenuates the inputs by a ratio of 2.5/3.3, converting the 0-3.3V accelerometer output to 0-2.5V. The reason for this is so the ADR4525 on-board precision 2.5V voltage reference can be used as a reference for the AD7124.  In this configuration there is a ?kHz LPF on each input consisting of R6A/R6B/CF6 and R7A/R7B/CF7. 

### [Return to Top of Page](https://github.com/ArrowElectronics/arrow-safari/wiki/Technical-Specifications)
### [Next- Schematics](https://github.com/ArrowElectronics/arrow-safari/blob/master/Safari_schematics_v1.1.pdf)
### [Previous- Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#table-of-contents)
### [Return to Home Page](https://github.com/ArrowElectronics/arrow-safari/wiki)

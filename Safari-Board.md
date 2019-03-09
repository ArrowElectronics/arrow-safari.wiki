
<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari_top.jpeg"  width="200" align="right" />
<br>
<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari_top.jpeg" width="200" hspace="40"/>

## Table of Contents
1. [Overview](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#overview)
2. [Main Components](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#main-components)
3. [Configurability](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#configurability)
4. [Technical Specifications](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#Technical-Specifications)
5. [Schematics](https://github.com/ArrowElectronics/arrow-safari/blob/master/Safari_schematics_v1.1.pdf)

## Overview
Arrow Electronics' 'Safari' is a multiple-input multi-channel Sensor Interface Board compatible with the 96Boards Mezzanine Card standards. It features Analog Devices' AD7124-8 19.2kSPS 24-bit Delta-Sigma ADC and allows the User to connect up to 8 differential or 16 single-ended output analog sensors, amplify, bias, digitize and filter the signals and forward to a 96Boards-compatible MCU board, where signals can be processed and sent via WiFi to the cloud.   

Safari has been designed to accommodate analog sensors such as but not limited to: temperature, acceleration, pressure, humidity and more- basically anything that puts out an analog voltage can be processed. Input range is 0-2.5V; additionally inputs AIN6 and AIN7 have on-board resistive divider networks which extend the input range to 0-3.3V. 

## Main Components
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_components_top.JPG"/>
   </p>

The Safari board has the following major components- refer to diagrams:
1. Analog Devices AD7124-8BBCPZ 24-bit 16-Channel 19.2kSPS Delta-Sigma ADC
2. Analog Devices ADM1185ARMZ-1 Quad-Input Voltage Monitor and Power Sequencer
3. Screw-terminal inputs for all 16 channels and external voltage reference
4. LEDs to indicate power for both Safari and Meerkat boards
5. 40-Pin low-speed connector compatible with 96Boards specifications
6. Jumpers for inputs AIN15 and AIN16 to select between on-board voltage reference and external inputs
7. Jumpers to configure resistive dividers on inputs AIN6 and AIN7
8. Analog Devices ADP7118ARDZ-3.3-R7 3.3V Low Dropout Voltage Regulator
9. Analog Devices ADR4525BRZ-R7 Precision 2.5V Voltage Reference

<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_components_bottom.JPG"/>
   </p>

#### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board)

## Configurability
Safari offers a lot of flexibility for the User from both a hardware and software perspective. 

## Hardware
The board has 4 multiple-input connectors running along 3 sides. Each connector uses convenient screw-terminals for attaching sensor leads. Additionally, each connector has its own AVdd and GND connections to allow for a simpler and more streamlined layout when connecting multiple sensors. 

There are inputs for connecting two different external voltage references (REF1 and REF2) which can be utilized by the AD7124-8's ADC when performing conversions. Inputs for external source REF1 are available on connector J2. Jumpers JP5 and JP6 enable the User to select between the on-board precision voltage reference or an external reference for the 'REF2' inputs which are available on connector J4. Note these can also be used to connect one or two more sensors as well, since REF2+ and AIN14 share an input on the ADC, as do REF2- and AIN15.

Jumpers JP1-4 are connected to resistive dividers which allows use of Sensors with a maximum output of either 2.5V or 3.3V on inputs AIN6 and AIN7.  
If the User wishes to use an external supply voltage source for 5V, AVdd or IOVdd, the board has been designed to accommodate this; zero ohm resistors R61, R62 or R63 can be unsoldered and the external supply connected to TP53, TP59 and/or AVdd.

For maximum configurability all surface-mount passive components (resistors, capacitors, inductors) are sized 0805 which is large enough for removal and replacement using hand soldering techniques. If the User wishes to modify the low-pass filter on an input for example they can do so this way.

#### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board)

## Software
The main component on Safari is the AD7124-8 Analog-to-Digital converter- see diagram below. This is more than just a simple ADC; it offers a high level of integration, replacing many discrete components with a single I.C. As shown in the block diagram configurable settings include:

For each channel-
1. Enable or disable, Positive and Negative input source selection 
2. Gain- selectable from 1 to 128
3. Input Buffers to allow for use of high-impedance sensors 
4. Digital filters- type of filter, sampling rate, notch filters
5. Voltage reference used by the ADC- internal, external- REF1, REF2, AVdd- as well as whether buffers are enabled on the + or - signals from the reference
6. Internal current sources and bias voltages which can be sent out from the I.C., turning inputs into output sources

Global for all channels-

7. Power level (low, medium, high); channel sequencing; diagnostics; clock source; etc.

### AD7124-8 Block Diagram
<p align="center">
   <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/AD7124_block_numbered.JPG"/>
   </p>

For a full list of configuration settings refer to the 'Registers' section in the AD7124-8 datasheet which can be found by clicking [here](https://www.analog.com/media/en/technical-documentation/data-sheets/ad7124-8.pdf).

#### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board)

## Technical Specifications
Safari is compatible with the [96Boards Mezzanine Specifications](https://github.com/96boards/documentation/blob/master/mezzanine/files/mezzanine-design-guidelines.pdf)
VCC: 5V from 96Boards provided to low-speed connector per 96Boards CE specification.
LPF on each input (except for AIN2, AIN3, AIN6, AIN7) consisting of 1kohm and 0.01uF. Single-pole, -20dB/decade, BW=1/(2 x pi x 1kohm x 0.01uF)= 15.9kHz. 
Inputs AIN2 and AIN3 the 1kohm resistor is replaced with a zero ohms jumper and the capacitor is not populated. The reason for this is to allow these to be used to deliver the ADC’s internal current sources to the RTD without incurring a voltage drop which would become a headroom issue. 
Inputs AIN6 and AIN7 have a resistive divider network consisting of R6A/R6B and R7A/R7B which are enabled via jumpers JP2 and JP4. This attenuates the inputs by a ratio of 2.5/3.3, converting the 0-3.3V accelerometer output to 0-2.5V. The reason for this is so the ADR4525 on-board precision 2.5V voltage reference can be used as a reference for the AD7124.  In this configuration there is a ?kHz LPF on each input consisting of R6A/R6B/CF6 and R7A/R7B/CF7. 

### [Next- Schematics](https://github.com/ArrowElectronics/arrow-safari/blob/master/Safari_schematics_v1.1.pdf)

#### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board)

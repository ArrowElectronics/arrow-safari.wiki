## Table of Contents
1. [Overview](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#overview)
2. [Main Components](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#main-components)
3. [Configurability](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board#configurability)

### Overview
Arrow Electronics' 'Safari' is a multiple-input multi-channel Sensor Interface Board compatible with the 96Boards Mezzanine Card standards. It features Analog Devices' AD7124-8 19.2kSPS 24-bit Delta-Sigma ADC and allows the User to connect up to 8 differential or 16 single-ended output analog sensors, amplify, bias, digitize and filter the signals and forward to a 96Boards-compatible MCU board, where signals can be processed and sent via WiFi to the cloud.   

Safari has been designed to accommodate analog sensors such as but not limited to: temperature, acceleration, pressure, humidity and more- basically anything that puts out an analog voltage can be processed. Input range is 0-2.5V; additionally inputs AIN6 and AIN7 have on-board resistive divider networks which extend the input range to 0-3.3V. 





### Main Components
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

### Configurability

Hardware


Software

#### [Return to Top](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Board)

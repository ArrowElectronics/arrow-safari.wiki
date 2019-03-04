### [How is the GUI getting the data to plot?](#Q1)
### [Why does there seem to be a delay in some of the temperature and pressure data timestamps?](#Q2)
### [Why MQTT and not REST?]
### [What programming language was used to create the demo?]
### [Why Python?]

Q1
How is the GUI getting the data to plot?
A: When the demo kit is connected to Wi-Fi, the temperature and pressure data is sent to Arrow Connect using MQTT and the accelerometer data is sent to the GUI using the serial (UART) connection. The GUI plots the accelerometer data when it is received from the serial port, while the temperature and pressure data are plotted by subscribing to the same Arrow Connect MQTT topic to which the demo kit is publishing. In the case when the demo kit is not connected to Wi-Fi, all data is sent to the GUI using the serial connection.
________________________________________
Q2: Why does there seem to be a delay in some of the temperature and pressure data timestamps.
A: This is a result of network latency. The demo kit is sending data to Arrow Connect while the laptop is receiving data from Arrow Connect, if the network is slow or congested there will be delays. There should be no missed packets due to the MQTT quality of service (QoS) setting.
________________________________________
Q: Why MQTT and not REST?
A: MQTT is lower power, allows for the device to always be connected to the cloud, and is faster than REST.
________________________________________
Q: What programming language was used to create the demo?
A: Python.
________________________________________
Q: Why Python?
A: Python was used because of it's portability across platforms, allowing the Safari demo to be run on any 96Boards platform with Python support.

### [Previous- Troubleshooting](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Troubleshooting)
### [Next- Modifying the demo for alternate sensors](https://github.com/ArrowElectronics/arrow-safari/wiki/Modifying-for-Alternate-Sensors)
### [Return to Appendix Table of Contents](https://github.com/ArrowElectronics/arrow-safari/wiki/Appendix)
<p float="left">
  <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/arrow_logo.jpg" alt="Arrow Logo" width="200" height="100"/>
  <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/adi_logo.png" alt="ADI Logo" width="200" height="100" align="right"/>
</p>

<hr style="height:5px; text-align:bottom">

### Description: Using Jupyter Notebooks you can pull up plots for the various sensors connected to the inputs of the Safari board.
#### Note: This requires a different image to be placed onto the SD card than is used to run the standalone GUI. Instructions for this are contained in the section 'Open the IPython Notebook' below.
# Prerequisites
1. Windows 10 PC
2. Meerkat 96Board
3. Safari 96Board Mezzanine Card
4. Git (optional)

# Installation Overview
* Note: These first 3 steps are for initial installation only. Once you have Anaconda installed, open Anaconda Navigator and skip to step #4.
1. [Obtain this repository](#obtain-this-repository)
2. [Install Anaconda 3](#installing-anaconda)
3. [Import Safari environment into Anaconda](#importing-safari-environment)
4. [Start Jupyter notebook using Safari environment](#start-jupyter-notebook)
5. [Open the IPython notebook](#open-the-ipython-notebook)

# Obtain This Repository
[Download](https://github.com/ArrowElectronics/arrow-safari/archive/master.zip) and extract this repository or if you have Git installed, you can clone it to your local machine. Place in your C:\Users\username\ directory or lower. To clone it using Git, open Git, cd to this directory and enter the following command
<br>`git clone https://github.com/ArrowElectronics/arrow-safari.git` 

# Installing Anaconda
1. Download and install [Anaconda](https://www.anaconda.com/products/individual)
    - Leave all settings as the default
2. Launch Anaconda Navigator

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-IPython-Notebook)

# Importing Safari Environment
1. In Anaconda Navigator, select the **Environments** tab
![Anaconda Navigator Environment](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_navigator.png)
2. Select **Import**

![Import Environment](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_environments.png)

3. Name your environment **Safari**

4. Set the Specification File as **safari_env.yaml** that was downloaded/cloned with this repository

![Import Filled](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_import_filled.png)

5. Select **Import**. Note: This takes a few minutes- be patient!

6. Once the import is complete, you will see a new environment named **Safari** in the list of available environments

![Import Complete](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_env_imported.png)

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-IPython-Notebook)

# Start Jupyter Notebook
1. After the Safari environment has been imported, Select the **Home** tab
![Anaconda Home](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_home.png)

2. Ensure the **Applications on** dropdown menu is set to **Safari**
![Applications On](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_home_apps.png)

3. Find the Jupyter Notebook application and select **Launch**
![Jupyter Launch](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_jupyter_launch.png)

4. Jupyter will launch a web browser and allow you to run IPython notebooks
![Jupyter Running](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Jupyter_running.JPG)

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-IPython-Notebook)

# Running the Safari Demo Notebook

## Introduction
This demo is designed to demonstrate the functionality of the AD7124 using Arrow's Safari 96Board mezzanine card.

## Open the IPython Notebook
1. With Jupyter Notebook running, click on 'arrow-safari-master' to navigate to the location of Safari_IPython.ipynb.
2. Click the filename **Safari_IPython.ipynb** to launch the notebook.
    - The notebook should open in a new tab
![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_directory.png)
Note: If you are unable to locate the files you downloaded/cloned earlier please follow the instructions [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html) to change the starting directory of Jupyter.

## Required Components:
1. [Novtech Meerkat 96Board](https://www.arrow.com/en/products/meerkat-001-013-0202/novtech-inc)
2. Arrow Safari Multi-Sensor Input 96Boards Mezzanine Card - p/n 96B-05SENSORADC-V2.0-ARROW
3. [12V/2A Power Supply](https://www.arrow.com/en/products/wm24p6-12-a-ql/autec-power-systems) (Not Pictured)
4. [8GB or larger MicroSD Card](https://www.arrow.com/en/products/3259/adafruit-industries) (Not Pictured)
5. [USB-to-UART Cable](https://www.arrow.com/en/products/cab-12977/sparkfun-electronics) (Not Pictured)
6. [Analog Devices ADXL203EB Accelerometer Eval Board](https://www.arrow.com/en/products/adxl203eb/analog-devices)
7. [4-pin Connector Cable](https://www.arrow.com/en/products/search?datasheets=true&selectedType=product&q=IDSS-04-S-06.00-ST4) (not shown)
8. [Adafruit 3290 PT100 RTD Temperature Probe](https://www.arrow.com/en/products/3290/adafruit-industries)
9. [Sensirion SDP816-125PA Differential Pressure Sensor](https://www.arrow.com/en/products/sdp816-125pa/sensirion-ag) (not shown)

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari-Kit-Unassembled.JPG" alt="Safari Kit Unassembled"/>

## Flashing The SD Card
For the Safari kit the Meerkat board requires an 8GB microSD card with the necessary software downloaded (flashed) onto it. Here are the instructions for doing this.

1. Obtain 8GB or larger microSD card
2. Download the image 'safari_v2.img.bz2'
3. Extract image using winzip, 7zip, etc. File name will now be 'safari_v2.img'
4. Format microSD card to 'FAT32' using 'SD Card Formatter' or another program
5. Using balenaEtcher or similar software transfer image from your PC to the memory card

## Board Preparation
### 1. Insert Memory Card
Insert microSD card containing Linux OS and Safari demo into Meerkat.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/SD_card.JPG" alt="SD Card" width="600" height="500"/>

### 2. Set DIP Switch to Boot from SD Card
Turn the Meerkat board over and identify the small DPDT DIP switch on the bottom. Make sure both switches 1 and 2 are in the ON position as shown.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_bottom_DIP.jpeg" alt="Meerkat Bottom DIP" />

### 3. Bend Connector to Provide Clearance
Before connecting the Safari and Meerkat boards together it is necessary to modify one of the connectors. This will provide clearance for the Safari board and allow access to pins which are needed for the UART connection. Very carefully bend the 3 pins on connector J3 located next to the power input jack on the Meerkat board taking special care not to rip it off the board while doing so.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_top_pins.jpeg" alt="Meerkat Top Pins" width="600" height="500"/>
<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Meerkat_side_pins.jpeg" alt="Meerkat Side Pins" width="600" height="500"/>

### 4. Connect Safari Mezzanine to Meerkat
Assemble Safari board on top of Meerkat board using the mating low-speed connectors on each board. It should like this:

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari-Kit-Assembled.jpg" alt="Safari Kit Assembled" width="600" height="500"/>

## Power Test
Before connecting anything to the inputs it is a good idea to test the power to both the Meerkat and Safari boards first.
1. Plug AC-to-DC power supply into AC wall outlet and insert barrel jack into receptacle on the Meerkat board.
2. Check that all 4 LEDs on the Safari- red, blue, yellow, green- are on. These LEDs correspond to the following power supplies:
       Red: 5VDC output from Meerkat
       Blue: 1.8VDC output from Meerkat
       Yellow: 3.3VDC supply 'AVDD' on Safari board
       Green: 1.8VDC supply 'IOVDD' on Safari board

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Power_LEDs.jpeg" alt="Power LEDs" width="600" height="500"/>

3. Check LEDs
       (a) If these are all lit up, we are ready to go to the next step which is connecting the sensors. Remove power to the Meerkat board before proceeding to this step.
       (b) If the LEDs are not all lit up, there is a problem with a power supply. Using a multimeter and the schematics, troubleshoot and identify the problem and fix before proceeding.

## Safari Sensor Connections
The demo software allows you to connect the Analog Devices ADXL203EB accelerometer eval board, Adafruit 3290 RTD temperature probe and Sensirion SDP816-125PA differential pressure sensor and view the outputs.

### ADXL203EB Accelerometer Eval Board
Connect 4-pin connector cable to the ADXL203EB accelerometer board leaving pin ST unconnected. Identify the color of the wire connected to pin +V on the ADLX203EB; connect the other end to Safari board connector J1 pin 1 (AVdd) and tighten down using a small screwdriver. Similarly connect the wire on pin X to J1 pin 2 (IN0) on Safari, and the wire on pin G to J1 pin 4 (ground). See picture below.

### Adafruit 3290 RTD Temperature Probe
This is a little tricky. Using 22-26 gauge insulated wire, cut small pieces and insert into terminal J2 on Safari as shown in these diagrams, tightening down on corresponding screws.

1. Connect wire between pins IN2 and REF+
2. Connect wire between pins IN3 and IN5
3. Connect wire between pins REF- and IN4
4. Connect precision resistor between REF+ and REF-
5. Now take the RTD probe and determine which two wires are connected together at one end by using an ohmmeter. Resistance should be approximately zero ohms. Take the wire which is not connected directly to the others (resistance approx 100 ohms) and connect to J2 pin 6 (IN4) (will have to loosen screw first). Take one of the remaining wires and connect to J2 pin 5 (IN5) and the other wire to J2 pin 6 (HDRM).

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Safari_sensor_wiring.png" alt="Safari Sensor Wiring"/>

### Sensirion SDP816-125PA Differential Pressure Sensor
1. Connect wiring harness to the pressure sensor
2. Connect wires for OCS and GND together (pins 3 and 1- see diagram) then connect to AGND on board
3. Connect wire from VDD on sensor (pin 2) to AVDD on board
4. Connect wire from AOUT on sensor (pin 4) to IN6 on board

## Running the Demo
### 1. Connect UART Cable
Connect the USB-to-UART cable between connector J3 on the Meerkat board and any available port on your PC.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/UART_connections.jpg" alt="UART Connections"/>

### 2. Set Jumpers on Top of Safari Board
Set jumpers on top of Safari board as follows (see picture below):

|Jumper|Settings| Description
-------|--------|-------------
|JP1|off|enables 30.9k resistor R6A for resistive divider on input IN6
|JP2|on|enables 100k resistor R6B for resistive divider on input IN6
|JP3|off|enables 30.9k resistor R6A for resistive divider on input IN7
|JP4|on|enables 100k resistor R6B for resistive divider on input IN7
|JP5|across pins 1-2|enables positive output (2.5V) from precision voltage reference U5
|JP6|across pins 3-4|enables negative output (GND) from precision voltage reference U5

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/test_jumpers.PNG" alt="Test Jumpers"/>

### 3. Connect Power Supply
Connect the 12V power supply to the Meerkat board. Wait approximately 15 seconds for the Meerkat to fully boot.

### 4. Identify COM Port
On your PC running Windows 10 open up Device Manager. Look under 'Ports' and make a note of which COM port the Meerkat is connected to. If there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Device_Mgr_Ports.JPG" alt="Device Manager Ports"/>

### 5. Run The Cells Below
Run the cells below in sequence from top to bottom. Upon running the cell which initializes the required classes, a control widget and a pop-up containing data plots will appear.

<span style='color:red'><strong>Please note that there are multiple programs contained in this notebook. There is a Stop Sign located at the end of each program where you should stop for the given program.</strong></span>

To execute a cell:
1. Select the cell you wish to run by clicking the white space surrounding it. A blue border will appear around the cell.

    <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/jupyter_cell_selected.PNG" alt="Jupyter Cell Selected"/>

2. Click the <strong>Run</strong> button at the top of the notebook to run the selected cell. Alternatively, you can use the CTRL+Enter keyboard combination to run the selected cell.
    - You can run the cells with markdown code in them, they have no effect on the program
    
3. After the cell has been run, a number indicating the current execution step will be inserted between the brackets on the left side of the cell.

    <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/jupyter_cell_executed.PNG" alt="Jupyter Cell Executed"/>
    
    - Occasionally, after running the cell an asterisk may appear instead of a number, this indicates the cell is busy. Simply run the cell again to force/continue code execution.

    <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/jupyter_cell_busy.PNG" alt="Jupyter Cell Busy"/>


If you make a mistake or run into problems, click <strong>Kernel -> Restart & Clear Output</strong> in the toolbar at the top of the page and start again. This clears the kernel of any variables or functions that may have been created in the previous program.

<hr style="height:1px">

# Modifying the AD7124 On-Chip Registers

#### If you would like to modify the functionality of the AD7124, follow the below steps

## Open the IPython Notebook
1. With Jupyter Notebook running, click on 'arrow-safari-master' to navigate to the location of Safari_IPython_Modifying_Registers.ipynb.
2. Click the filename **Safari_IPython_Modifying_Registers.ipynb** to launch the notebook.
    - The notebook should open in a new tab
![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_directory.png)
Note: If you are unable to locate the files you downloaded/cloned earlier please follow the instructions [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html) to change the starting directory of Jupyter.

1.Restart the kernel and clear the output by clicking <strong>Kernel -> Restart & Clear Output</strong> in the toolbar at the top of the page. This clears the kernel of any variables or functions that may have been created in the previous program.

2.Create a copy of the ad7124_default_config.py file and name it 'ad7124_custom_config.py'. This newly created file will be used for all of the custom modification you would like to make.

# Running Test Mode

#### If you would like to run the test mode, which enables all of the channels, follow the steps below

## Open the IPython Notebook
1. With Jupyter Notebook running, click on 'arrow-safari-master' to navigate to the location of Safari_IPython_Test_Mode.ipynb.
2. Click the filename **Safari_IPython_Modifying_Registers_Test_Mode.ipynb** to launch the notebook.
    - The notebook should open in a new tab
![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_directory.png)
Note: If you are unable to locate the files you downloaded/cloned earlier please follow the instructions [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html) to change the starting directory of Jupyter.

1.Restart the kernel and clear the output by clicking <strong>Kernel -> Restart & Clear Output</strong> in the toolbar at the top of the page. This clears the kernel of any variables or functions that may have been created in the previous program.

2.First we need to import the Serial and Data modules required for the demo. We will also set the Matplotlib backend to provide a pop-up window for our data plots

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-IPython-Notebook)
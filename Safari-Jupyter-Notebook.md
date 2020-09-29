<p float="left">
  <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/arrow_logo.jpg" alt="Arrow Logo" width="200" height="100"/>
  <img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/adi_logo.png" alt="ADI Logo" width="200" height="100" align="right"/>
</p>

<hr style="height:5px; text-align:bottom">

### Description: Using Jupyter Notebook you can pull up plots for the various sensors connected to the inputs of the Safari board.
### 
#### Note: This requires a different image to be placed onto the SD card than is used to run the standalone GUI. Instructions for this are contained in the section [Flashing the SD Card](#flashing-the-sd-card) below.

# Table of Contents
1. [Software Installation](#Software-Installation)
2. [Hardware Components](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Hardware)
3. [Power Test](https://github.com/ArrowElectronics/arrow-safari/wiki/Power-Test)
4. [Input Test](https://github.com/ArrowElectronics/arrow-safari/wiki/Test-Mode-in-Jupyter-Notebook)
5. [Connect Sensors](https://github.com/ArrowElectronics/arrow-safari/wiki/Connect-Sensors)
6. [Running the Demo](https://github.com/ArrowElectronics/arrow-safari/wiki/Running-Demo-in-Jupyter-Notebook)
7. [Modifying the AD7124 Register Settings](https://github.com/ArrowElectronics/arrow-safari/wiki/Modifying-the-AD7124-Registers)
8. [Theory of Operation](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Theory-of-Operation) <br>

# Prerequisites
1. Windows 10 PC
2. Meerkat 96Board
3. Safari 96Board Mezzanine Card
4. Git (optional)

# Software Installation
* Note: These first 3 steps are for initial installation only. If Anaconda is already installed, step #2 may be skipped. If the Safari environment has already been imported into Anaconda, step #3 may be skipped also.
1. [Obtain this repository](#obtain-this-repository)
2. [Install Anaconda 3](#installing-anaconda)
3. [Import Safari environment into Anaconda](#importing-safari-environment)
4. [Start Jupyter notebook with the Safari environment](#start-jupyter-notebook)
5. [Open the Notebook](#open-the-notebook)

# Obtain This Repository
The repository includes all of the files required to run the plotting application using Jupyter Notebooks, including the image containing the Linux OS and programs which will need to be transferred to the SD card.

Directions:

Create the directory `C:\Users\username\arrow_demos`. Download and extract [this repository](https://github.com/ArrowElectronics/arrow-safari/archive/master.zip) to the newly created directory.<br>
Alternatively, if you have Git installed you can clone it to your local machine by opening Git, cd'ing to this directory and entering the following command:
<br>`git clone https://github.com/ArrowElectronics/arrow-safari.git` 

# Installing Anaconda
1. Download and install [Anaconda](https://www.anaconda.com/products/individual)
    - Leave all settings as the default

2. Launch Anaconda Navigator

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Jupyter-Notebook)

# Importing Safari Environment
1. In Anaconda Navigator, select the **Environments** tab
    
    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_navigator.png" alt="Anaconda Import" height="600" width="600"/>

2. Select **Import**
    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_environments.png" alt="Import Select" height="600" width="600"/>

3. In the window that opens name your environment **Safari** as shown in the picture below. 
4. Click on the folder icon and navigate to C:\Users\username\arrow_demos\arrow-safari-master\safari_env.yaml.

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_import.png" alt="Import"/>

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_import_filled.png" alt="Import Filled"/>

5. Select **Import**. Note: This takes a few minutes- be patient!

6. Once the import is complete, you will see a new environment named **Safari** in the list of available environments

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_env_imported.png" alt="Safari Imported" height="600" width="600"/>

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Jupyter-Notebook)

# Start Jupyter Notebook
1. After the Safari environment has been imported, Select the **Home** tab

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_home.png" alt="Safari Home" height="600" width="600"/>

2. Ensure the **Applications on** dropdown menu is set to **Safari**

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_home_apps.png" alt="Home Apps" height="600" width="600"/>

3. Find the Jupyter Notebook application and select **Launch**

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/anaconda_safari_jupyter_launch.png" alt="Jupyter Launch" height="600" width="600"/>

4. Select your preferred browser
    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/browser_selection.png
" alt="Browser selection" />

5. Jupyter will launch a web browser and allow you to run the Notebook

    <br/><img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Jupyter_running.JPG" alt="Jupyter Running" height="600" width="600"/>

### [Next-Safari Demo Hardware Components](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Demo-Hardware)
### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-Jupyter-Notebook)

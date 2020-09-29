### Once you have connected the hardware, downloaded the software and installed the image on the SD card you are ready to run the demonstration. <br>
This allows you to plot the outputs of the sensors using the Jupyter Notebook application. 

## 1. Connect Power Supply
Connect the 12V power supply to the Meerkat board. Wait approximately 15 seconds for the Meerkat to fully boot.

## 2. Identify COM Port
On your PC running Windows 10 open up Device Manager. Look under 'Ports' and make a note of which COM port the Meerkat is connected to. If there are multiple devices listed, you can unplug the USB cable and plug it back in to identify the right one.

<img src="https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Device_Mgr_Ports.JPG" alt="Device Manager Ports"/>

## 3. Open the Jupyter Notebook
1. With Jupyter Notebook running, click on 'arrow-demos' then 'arrow-safari-master' to navigate to the location of Safari_IPython.ipynb.

![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/arrow_demos_link.JPG)

![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/arrow_safari_master_link.JPG)

2. Click the filename **Safari_IPython.ipynb** to launch the notebook.
    - The notebook should open in a new tab
![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/Jupyter_IPython_Notebook_Select.PNG)
Note: If you are unable to locate the files you downloaded/cloned earlier please follow the instructions [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html) to change the starting directory of Jupyter.

## 4. Run the program
 Follow the instructions inside the notebook to plot the sensor data.

### The AD7124's internal register setting determine the gain, channels selected, output data rate, filters and all other settings. If you would like more information on how to modify these click [here](https://github.com/ArrowElectronics/arrow-safari/wiki/Modifying-the-AD7124-Registers)

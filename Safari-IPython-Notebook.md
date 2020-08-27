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

# Open the IPython Notebook
1. With Jupyter Notebook running, click on 'arrow-safari-master' to navigate to the location of Safari_IPython.ipynb.
2. Click the filename **Safari_IPython.ipynb** to launch the notebook.
    - The notebook should open in a new tab
![Notebook Select](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_directory.png)
Note: If you are unable to locate the files you downloaded/cloned earlier please follow the instructions [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html) to change the starting directory of Jupyter.

3. Follow the instructions contained in the notebook to download the image and flash the SD card, setup the hardware and run the plotting program.
![Notebook Running](https://github.com/ArrowElectronics/arrow-safari/blob/master/images/safari_notebook_running.PNG)

### [Go to top of page](https://github.com/ArrowElectronics/arrow-safari/wiki/Safari-IPython-Notebook)

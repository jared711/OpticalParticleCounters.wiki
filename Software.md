# Overview

This repository contains python scripts used to run sensors inside the calibration tank and collect data from them. It is currently set up on the Raspberry Pi in FB 125, but can be cloned to any computer.

# Downloading the Repository
## Using _Git_

On a Linux machine, the easiest way to download the repository is through the _Git_ on the command line. _Git_ comes with most Linux operating systems, but if you don't have it downloaded, you'll need to do that first. To see whether git is installed already, open a terminal and run the following command:

`$ git version`

If you get `-bash: git: command not found`, then you can install _Git_ with the following command:

`$ sudo apt-get update`
`$ sudo apt-get install git-all` 

Once you have _Git_ installed, open a terminal and navigate to the _home_ or _~_ directory on the raspberry pi in FB 125. Then use git clone to download the repository.

`$ cd ~`
`$ git clone https://github.com/jared711/OpticalParticleCounters.git`

# Python Scripts

The scripts for running the sensors are written for Python3, so you need to have Python3 installed. To check whether it is already installed, run the following command in the terminal:

`$ python3 --version`

If you get `-bash: python3: command not found`, then you can install Python3 with the following command:

`$ sudo apt-get update`
`$ sudo apt-get install python3.4`

## _pyusbiss_ Package

The script for the Alphasense OPC-N2 relies on the _pyusbiss_ repository. You can download it using pip.

`$ pip3 install py-opc [--upgrade]`
`$ pip3 install git+https://github.com/DancingQuanta/pyusbiss.git`

## Command Line

Now you should be able to run any of the scripts from the terminal. First make sure you are in the _OpticalParticleCounters_ directory:

`$ cd ~/OpticalParticulateCounters`

Then run a script:

`$ python3 CHECK.py`

You can replace `CHECK.py ` with any other script in the folder. These are `BOTH.py`, `OPC-N2.py`, `NOVA.py`, `SHINYEI.py`, and `STAGNANT.py`.

To finish the experiment, use `ctrl + c`. The screen should output `Files written. To start new files, press 'y' then Enter, to quit, press only Enter`. Normally, the user just presses `Enter` so they can clean out the system and readjust the sensors.

### Script descriptions

`CHECK.py ` runs both the Alphasense OPC-N2 and the NOVA SDS-011 sensors and prints their ouputs to the screen. It does not save any data to file.

`BOTH.py` runs both the Alphasense OPC-N2 and the NOVA SDS-011 sensors, prints their ouputs to the screen, and creates new files in _OpticalParticleCounters/DATA/OPCData_ and _OpticalParticleCounters/DATA/NOVAData_.

`OPC-N2.py` runs only the Alphasense OPC-N2, prints its output to the screen, and creates a file in _OpticalParticleCounters/DATA/OPCData_.

`NOVA.py` runs only the NOVA SDS-011, prints its output to the screen, and creates a file in _OpticalParticleCounters/DATA/NOVAData_.

`STAGNANT.py` runs only the Alphasense OPC-N2, prints its output to the screen, and creates a file in _OpticalParticleCounters/DATA/OPCData_. It turns the sensor on for 5 seconds (collecting 10 measurements) every 10 minutes over a 3 hour period.

`SHINYEI.py` is currently under development. It will run the Shinyei PPD42NS dust sensor, print its output to the screen, and create a file in a new folder.

## Common Errors

`Your firmware version could not be automatically detected. This is usually caused by bad wiring or a poor power supply. If niether of these are likely candidates, please open an issue on the GitHub repository at https://github.com/dhhagan/py-opc/issues/new` is an error leftover from the SPI interfacing code borrowed from dhhagan. It seems to occur when the OPC-N2 hasn't had enough time to warm up. Just run the script again and the error should disappear.

`Error: Please close all open files in the DATA directory and try again` is caused by having a file from _OpticalParticleCounters/DATA/OPCData_ or _OpticalParticleCounters/DATA/NOVAData_ open when trying to run a script. Just close all open files and try again. If the problem persists, open the _OpticalParticleCounters/DATA/OPCData_ and _OpticalParticleCounters/DATA/NOVAData_ to check for any files that begin with `~` and delete them. Make sure to show hidden files with `ctrl + h` when doing this.

# Folders

## DATA Folder

The _DATA_ folder is where all data from experiments are kept. There are three subfolders, _OPCData_, _NOVAData_, and _GoodData_. The first two are the default locations where data from the Alphasense OPC-N2 and the NOVA SDs-011 are written to file. When an experiment is finished successfully, the written files should be renamed with descriptive titles and moved to _GoodData_ by the user.

## Pictures Folder

The _Pictures_ folder contains the pictures of the physical setup that are used in this wiki.
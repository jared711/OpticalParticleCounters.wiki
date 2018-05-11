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

### Script descriptions

`CHECK.py ` runs both the Alphasense OPC-N2 and the NOVA SDS-011 sensors and prints their ouputs to the screen. It does not save any data to file.
`BOTH.py` runs both the Alphasense OPC-N2 and the NOVA SDS-011 sensors, prints their ouputs to the screen, and creates new files in `OpticalParticleCounters/DATA/OPCData` and `OpticalParticleCounters/DATA/NOVAData`.
`OPC-N2.py` runs only the Alphasense OPC-N2, prints its output to the screen, and creates a file in `OpticalParticleCounters/DATA/OPCData`.
`NOVA.py` runs only the NOVA SDS-011, prints its output to the screen, and creates a file in `OpticalParticleCounters/DATA/NOVAData`.
`SHINYEI.py` is currently under development. It will run the Shinyei PPD42NS dust sensor, print its output to the screen, and create a file in a new folder.
`STAGNANT.py` Runs

## Common Errors

## Editing Scripts

# DATA folder

# Pictures Folder
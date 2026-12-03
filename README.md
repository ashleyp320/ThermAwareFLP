# Thermal Aware Processor Floor Planning

## Project Overview
This project was built off of Hotspot v7.0 software provided by the link (https://github.com/uvahotspot/HotSpot), with modifications to the already existing "example 2" folder.

This project expands HotSpot's example 2 by analyzing different floor plan arrangements (.flp files) of the Alpha EV6 inspired processor model to see how a change in floor plan affects peak temperature. 

The following floor plans have been created within example 2:
- A: A copy of the ev6.flp original Alpha EV6 floorplan
- B: Moving the two Integer Register blocks to the left
- C: Moving the two Integer Register blocks below the Integer Execution block
- D: Separating the two Integer Register blocks
- E: A combination of floorplan C and D to separate the two Integer Register blocks

## Required Dependencies
This software is recommended to be ran on Linux or WSL environments.
The following programs are required in your environment to run this software.

1. Compiler and Build Tools:
	```bash
	sudo apt install build-essential
	```
2. Python3
	```bash
	sudo apt install python3
	```
3. NumPy and Matplotlib
	```bash
	sudo apt install python3-numpy python3-matplotlib
	```
4. Perl
	```bash
	sudo apt install perl
	```


## Installation and Setup Instructions

1. Clone the Repository
	```bash
	git clone https://github.com/ashleyp320/ThermAwareFLP
	cd ThermAwareFLP
	```
2. Build HotSpot
	```bash
	cd HotSpot && make
	```

## How To Run The Code

1. Move into your example 2 directory in HotSpot
	```bash
	cd examples/example2
	```
2. Run one of the run.sh files to see the heatmap of the particular floorplan
	```bash
	bash runA.sh
	```
3. Depending on your environment, you might have to make this file executable before you can run the run.sh files. 
	```bash
	chmod u+x ../../scripts/grid_thermal_map.pl
	```
4. The corresponding heatmap "gcc.png" file of the floor plan will be generated in the example2/outputs directory.


## Repository Contents

This repository contains all the necessary files to run the HotSpot software. HotSpot has built-in example files located in the examples/ directory. The examples/example2, files contain the following additional files needed for this project.

Floor plan files for each arrangement:
- A_original.flp
- B_horizontal.flp
- C_vertical.flp
- D_separated.flp
- E_combined.flp

Bash code to run each floor plan:
- runA.sh
- runB.sh
- runC.sh
- runD.sh
- runE.sh

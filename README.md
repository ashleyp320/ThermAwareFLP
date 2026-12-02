# Thermal Aware Processor Floor Planning

## Project Overview
This project was built off of Hotspot v7.0 software provided by the link (https://github.com/uvahotspot/HotSpot), with modifications to the already existing "example 2" folder.


## Installation and Setup Instructions

1. Clone the Repository
	```bash
	git clone https://github.com/ashleyp320/ThermAwareFLP
	cd ThermAwareFLP
	```
2. Install required dependencies - Python3
   	``` bash
   	sudo apt install python3 python3-pip
   	```
3. Build HotSpot
	```bash
	cd HotSpot && make
	```

## How To Run The Code

1. Move into your example 2 directory in HotSpot
	```bash
	cd HotSpot/examples/example2
	```
2. Run one of the run.sh files to see the heatmap of the particular floorplan
	```bash
	bash runA.sh
	```
3. The heatmap .png file will be generated in the outputs directory.


## Repository Contents

This repository contains all the necessary files to run the HotSpot software. HotSpot has built in example files located in the examples/ directory. The examples/example2, files contain the following additional files needed for this project.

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

# Design

The design of my solar charger consists of three major sections: the voltage regulator, the microcontroller charging regulator, and the battery and USB access ports. The DC Voltage incoming from the solar panel is regulated down to 5V, courtesy of the LM338 5A Adjustable Regulator, and a current controlled charging circuit. From there, the five volts are sent into the Arduino controlled charging circuit, where the software analyzes the charge remaining on the battery and adjusts the amount of voltage being sent to the battery via a MOSFET and pulse width modulation signal. From there the voltage is sent to the battery to be charged, below is a basic block diagram of the basic function of my project as well as the schematics and BOM for the project as it currently stands.

### Block Diagram
![The Basic Working Block Diagram](https://github.com/Ingenuier/ENGR460Project/blob/master/Solar%20Charger.png)
### Reasoning

# Schematic
![The KiCAD Schematic](https://github.com/Ingenuier/ENGR460Project/blob/master/SolarSchematic.png)

![The Pcbnew Schematic](https://github.com/Ingenuier/ENGR460Project/blob/master/SolarPCB.png)

# Bill of Materials
![The Interactive BOM](https://github.com/Ingenuier/ENGR460Project/blob/master/Bomimage.png)


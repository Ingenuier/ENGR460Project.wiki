# Design

The design of my solar charger consists of three major sections: the voltage regulator, the microcontroller charging regulator, and the battery and USB access ports. The DC Voltage incoming from the solar panel is regulated down to 5V, courtesy of the LM338 5A Adjustable Regulator, and a current controlled charging circuit. From there, the five volts are sent into the Arduino controlled charging circuit, where the software analyzes the charge remaining on the battery and adjusts the amount of voltage being sent to the battery via a MOSFET and pulse width modulation signal. From there the voltage is sent to the battery to be charged, below is a basic block diagram of the basic function of my project as well as the schematics and BOM for the project as it currently stands.

### Block Diagram
![The Basic Working Block Diagram](https://github.com/Ingenuier/ENGR460Project/blob/master/Solar%20Charger.png)
### Primary Components
* 12+V Solar Panel
* LM338 Adjustable Voltage Regulator
* Arduino UNO R3
* TMP36 Temperature Sensor
* IRF510 MOSFET

## Schematic
![The KiCAD Schematic](https://github.com/Ingenuier/ENGR460Project/blob/master/SolarSchematic.png)

## PCB 1.0
![The Pcbnew Schematic](https://github.com/Ingenuier/ENGR460Project/blob/master/SolarPCB.png)
### Installation
When assembling V1.0 These instructions will come in handy.
1. Start with the surface mount parts first, these are the hardest to place but the easiest to solder. ideally, you will want a pick and place machine and a reflow oven, but some electrical tweezers and a toaster oven can do the trick as well. Make sure you clean the tip of your solder syringe afterward as well.
2. Once the surface mount parts are baked in place, add the through-hole components next. These are generally easier to solder but you will have an easier time if you have something to hold the PCB in place.
3. Install the Arduino. I do not recommend soldering the Arduino to the PCB in case you wanted to use it for other projects so I do recommend soldering some header pins to the Arduino UNO R3 footprint for quick and easy removal.

### Bill of Materials
In order to make assembly of the PCB easier, I have included an interactive HTML bill of materials, the link to which can be found [here](https://github.com/Ingenuier/ENGR460Project/blob/master/ibom.html). Note that you will need to save this file to your computer and open it with your preferred browser for it to work properly. In addition, I have provided an image of the bill of materials below.
![The Interactive BOM](https://github.com/Ingenuier/ENGR460Project/blob/master/Bomimage.png)


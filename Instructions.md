# Table of Content
- [Important Notes](#important-notes)
- [Assembly](#assembly)
  * [PCB v3.0](#pcb-v30)
  * [PCB v1.3/1.4](#pcb-v13)
  * [PCB v1.1](#pcb-v11)
- [Connectors](#connectors)
  * [v3.0 Connectors](#v30-connectors)
  * [WPC Connectors](#wpc-connectors)
  * [PDB to afterglow](#pdb-to-afterglow)
  * [Power](#power)
- [WPC Installation](#wpc-installation)
  * [Connections](#connections)
  * [Mounting](#mounting)
- [System 11 Installation](#system-11-installation)
  * [Connections](#connections-1)
- [Data East Installation](#data-east-installation)
  * [Connections](#connections-2)
  * [Mounting](#mounting-1)
- [Stern Whitestar Installation](#stern-whitestar-installation)
  * [Connections](#connections-3)
  * [Mounting](#mounting-2)
- [Fuse](#fuse)
- [Firmware Upload](#firmware-upload)
- [Test Mode Configuration](#test-mode-configuration)
- [LEDs](#leds)
- [Incandescents](#incandescents)
- [Pinball Machines](#pinball-machines)

# Important Notes
* Current board version is **v1.4**. Older revisions may have some limitations. Check the [board revisions](https://github.com/smyp/afterglow/wiki/Board-Revisions) page.
* When using a **v1.4** board using power from the columns then **do not connect the + pin** of the +/-18V connector. Only connect ground in this case.
* Board revision 1.3 has the J138 OUT connector pin 1 labelled on the wrong side! The pin labelled "1" is actually pin 9.
* When using the afterglow board, **connect all WPC lamp matrix connectors to the afterglow board**! Do not leave some of the connectors connected to the WPC PPD as it will cause undesired flows of current, damaging the input shift register.
* Switch 1 of the configuration DIP switch is inactive on board revisions 1.0-1.2 due to an unlucky pin assignment on the arduino.
* Regulating the input 18V to 5V requires some care. **Please read the [5V page](https://github.com/smyp/afterglow/wiki/Regulating-5V) and choose a solution for your board.**

# Assembly
## PCB v3.0
This board should be produced and populated in a factory. Some components like the RP2040 microprocessor are very hard to solder by hand.

## PCB v1.3/v1.4
Some tips for the assembly:
* Populate all SMD parts first, solder the connectors last
* Be careful when handling the MOSFETs, they are very sensitive to ESD damage
* Use pin header sockets for the Arduino - it would be very difficult to desolder it in case of problems

![Populated v1.3 board](https://github.com/smyp/afterglow/blob/master/docu/images/pcb_v13_populated.jpg)

## PCB v1.1
It's easiest to start with the SMD components as they have a very low profile. Next all ICs can be soldered, then all remaining parts. The MOSFETs are best populated last as they are the ones with the highest profile. Also, they are quite sensitive to ESD damage.

![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/pcb_v11_poulated.jpg)

Some components are optional:
1. The configuration DIP switch can be left unpopulated if you don't need the test modes
2. Some of the output MOLEX connectors (J133_OUT-138_OUT) might not be needed. Check how many connectors are used in your pinball machine.

# Connectors
## v3.0 Connectors
The PCB v3.0 allows to connect WPC machines directly on the PCB. See instructions below. The only difference compared to older revisions of the board is that the row input connector J138_IN is now a 11-pin connector which has two additional, unused row inputs on pins 10 and 11.

Data East, System 11 and Whitestar/S.A.M. games are connected via the "pin bender's hat".

## WPC Connectors
The PCBs from v1.1 onwards feature footprints for all 6 of the WPC lamp matrix connectors. However, most pinball machines do not use all of them, so you only need to populate the board accordingly.

## PDB to afterglow
In order to connect the afterglow board to the WPC power driver board you need to assemble two connector cables:
1. One 9 pin .156" to 9 pin .156" cable
2. One 9 pin .1" to 9 pin .1" cable

The length is approximately 20cm.

## Power

### v1.4 and above
Board revision 1.4 can use the +18V from the column connector (_J138 IN_). Do not connect the "+" pin on the +/-18V connector when powering the board like this!
The board can still be powered directly from a 18V source. When doing this, remove the zero Ohm resistor (bridge) R67 in order to cut the power input from the columns.<br/>
**You still need to connect ground (- pin of the +/-18V connector) to the power driver board!**

### v1.3 and below
The afterglow board needs to be supplied with 18V DC. The easiest way is to connect ground to a free pin on J103 on the WPC power driver board. The +18V can be hooked to the 18V test pin on the PDB with an alligator clip.


# WPC Installation
## Connections
The Afterglow board needs to be connected to the WPC Power Driver Board with the two cables described above.
**All** lamp connectors (J133-J138) must be connected to the Afterglow Board. Do not leave Lamp connectors connected to the WPC PPD!
For board revisions 1.3 and earlier the +18V input must be connected to the power driver board's 18V test point.
![Afterglow Connections](https://github.com/smyp/afterglow/blob/master/docu/afterglow_installation.svg)

## Mounting
The easiest location to mount the Afterglow Board is at the bottom of the backbox. This avoids having extensions for the lamp connectors.
There is also a 3D printable PCB holder made by biglouie on [Thingiverse](https://www.thingiverse.com/thing:4724480).

![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/ag_v13_mounting.jpg)
![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/ag_v13_mounting_2.jpg)
![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/ag_v13_mounting_3.jpg)

# System 11 Installation
## Connections
The Afterglow board can be hooked between the System 11 CPU Board and the Interconnect Board. This way the lamps remain connected to the Interconnect Board. 18V power can be taken from the 1J4 and 1J5 connectors of the CPU board.
![Afterglow Sys11 Connections](https://github.com/smyp/afterglow/blob/master/docu/afterglow_installation_sys11.svg)

# Data East Installation
## Connections
The Afterglow board can be connected directly to the Data East CPU board connectors CN6 (rows), CN7 (columns), CN4 (+18V) and CN5 (GND). For the output two adapter cables must be prepared.

![Afterglow DE Connections](https://github.com/smyp/afterglow/blob/master/docu/afterglow_installation_data_east.svg)
![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/data_east_installation_1.jpg)

## Mounting
The Afterglow board can be easily mounted at the right side of the backbox.
![Populated v1.1 board](https://github.com/smyp/afterglow/blob/master/docu/images/data_east_installation_2.jpg)

# Stern Whitestar Installation
## Connections
Installation in a Whitestar game is straightforward as power is available on the lamp column and row connectors (J13 and J12) on the power driver board. Note that the two power lines are unused on the original connectors.
![Afterglow Whitestar Connections](https://github.com/smyp/afterglow/blob/master/docu/afterglow_installation_whitestar.svg)

## Mounting
The board should fit right on the unused sockets in the backbox left to the PDB.
![Afterglow Whitestar Mounting](https://github.com/smyp/afterglow/blob/master/docu/images/ag_whitestar_mounting.jpg)

# Fuse

I propose to use a 250V 2A slow fuse. 

# Firmware Upload

## PCB v3.0
The RP2040 firmware can be uploaded by putting the chip in firmware update mode. This is achieved by pressing the boot select button (SW2, next to the USB port) when powering the board. A mass storage device will appear on your computer (connected via USB). Copy the UF2 firmware binary [provided in the repository](https://github.com/bitfieldlabs/afterglow/tree/master/afterglow_rp2040_firmware/firmware_binary_uf2) to this drive. The chip will reboot automatically and run the new firmware.

## PCB v1.5 and below
The firmware of the Arduino can be uploaded with the [Afterglow Configuration Tool](https://github.com/smyp/afterglow/wiki/Configuration-Software). It automatically fetches the latest revision from the repository.

Alternatively, the Arduino firmware can be uploaded with the [Arduino IDE](https://www.arduino.cc/en/Main/Software). You need to connect the Arduino on the afterglow board with your PC via a mini USB cable. Use the [newest sketch](https://github.com/smyp/afterglow/blob/master/afterglow_arduino/afterglow_arduino.ino) from the repository.

# Test Mode Configuration
The DIP switch (SW1) is used for basic configuration.

![Config Switch](https://github.com/smyp/afterglow/blob/master/docu/images/config_switch.jpg) 

## PCB version 3.0
The current firmware uses following switch assignment:
1. Switch 1 is used to enable test mode. In test mode some test patterns are played in a loop.
2. Switch 2 enables replay mode. In this mode a previously recorded pattern is replayed in a loop. In order to start a new recording you need to power up the device with both switch 1 (test mode) and switch 2 (replay mode) active. The required flash memory will be prepared at startup, this may take some seconds. Afterwards recording is ready (status LED blinking quickly). The recording is started by deactivating switch 1 while keeping switch 2 active. The recording takes about 64s, after that replay mode will be activated automatically.
2. TBD
4. Switch 4 enables pass-through mode. In this mode the input is replicated on the output directly.

## PCB versions 1.5 and below
The current firmware uses following switch assignment:
1. Switch 1 is used to enable test mode. In test mode some test patterns are played in a loop.
2. Switch 2 is used to enable replay mode. If test mode is enabled (switch 1), turning switch 2 on will activate the replay of the recorded pattern. Note: The replay feature must be compiled into the firmware binary, otherwise this switch has no effect.
3. (Firmware v106+) Switch 3 chooses the frequency of the matrix update. This has an effect on brightness of the lamps as well as the smoothness of the fading. If the switch is off, the frequency is set to 4kHz. If the switch is active 2kHz will be used.
4. (Firmware v107+) Switch 4 enables pass-through mode. In this mode the input is replicated on the output directly.

## Software configuration
Software configuration is done with the [Afterglow Configuration Tool](https://github.com/smyp/afterglow/wiki/Configuration-Software).

# LEDs
As any anti-flickering features (components) in the LEDs may interfere with the fast PWM operation, it is suggested to use the simplest possible LED lamps. The board has been tested with the cheapest China LEDs which contain only a LED (or two) plus a resistor.

![Cheap china LED](https://github.com/smyp/afterglow/blob/master/docu/images/china_led.jpg)

No significant flickering or other problems were observed with these. These are the LEDs featured in the [demo video](https://vimeo.com/249306605).

# Incandescents
The MOSFETs on the board are powerful enough to drive incandescent bulbs too. A test with all legacy bulbs shows a power consumption of about 0.1A at 18V per bulb when it is fully driven. However, it is **not recommended** to have more than half of the lamp matrix populated with incandescents.

![Afterglow 1.0 driving incandescent lamps](https://github.com/smyp/afterglow/blob/master/docu/images/pcb_v10_inc.jpg)

# Pinball Machines
The afterglow board has been reported to run successfully in following machines:
* WPC89
  * Williams Whitewater with Home ROM LH6
  * Creature from the Black Lagoon
  * Indiana Jones: The pinball adventure
  * Gilligan's Island
  * The Addams Family
  * Black Rose
  * Star Trek: The Next Generation
  * Bram Stoker's Dracula
  * ...and many more
* WPC95
  * Tales of the Arabian Nights
  * Junk Yard
  * Attack from Mars
  * ...and many more
* System 11
  * Whirlwind
* Data East
  * Jurassic Park
* Whitestar
  * Ripley's Believe It Or Not!
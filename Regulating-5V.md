# Regulating 5v
The 5V is used for the input and control side of the board. It powers the Arduino and all of the TTL components. As the Arduino doesn't like voltages at the edge where it can operate (brown out), the regulated 5V need to be treated with care.
Some options are noted here.

## Using a cheap LM7805 Regulator
It is possible to use a simple LM7805 regulator to obtain 5V from the input voltage. These regulators bypass the voltage if it drops below the minimum input level. I.e. if the input voltage slowly drops to 0V when the machine is turned off, the 5V will also start to slowly once the input drops below 6-7V.

The Arduino doesn't like this. When operated at the critical levels around ~2.7V, it may behave in an unpredicted way and may (and will!) even corrupt its own memory, both flash and EEPROM. This will lead to a malfunctioning board!

The solution is to change the brown out detection level of the Arduino from the default 2.7V to 4.3V. This will put the Arduino into reset as soon as the input voltage drops below 4.3V. The Arduino will be safe this way. However, fusing the Arduino requires physical pogrammer access as the fuses cannot be changed through the Arduino bootloader.
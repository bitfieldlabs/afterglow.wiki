# Regulating 5v
The 5V is used for the input and control side of the board. It powers the Arduino and all of the TTL components. As the Arduino doesn't like voltages at the edge where it can operate (brown out), the regulated 5V need to be treated with care.
Some options are noted here.

## Using a cheap LM7805 Regulator
It is possible to use a [simple LM7805](https://en.wikipedia.org/wiki/78xx) regulator to obtain 5V from the input voltage. These regulators bypass the voltage if it drops below the minimum input level. I.e. if the input voltage slowly drops to 0V when the machine is turned off, the 5V will also slowly drop once the input drops below 6-7V.

![Voltage Drop](https://github.com/smyp/afterglow/blob/master/scopes/AG_SMD/creature_voltage_stop.png)

The Arduino doesn't like this. When operated at the critical levels around ~2.7V, it may behave in an unpredicted way and may (and will!) even corrupt its own memory, both flash and EEPROM. This will lead to a malfunctioning board!

The solution is to change the [brown out detection](https://www.youtube.com/watch?v=G90Xd2ssxog) level of the Arduino from the default 2.7V to 4.3V. This will put the Arduino into reset as soon as the input voltage drops below 4.3V. The Arduino will be safe this way. However, fusing the Arduino requires physical pogrammer access as the fuses cannot be changed through the Arduino bootloader.

You can read here how to [build your own ISP](https://www.arduino.cc/en/Tutorial/ArduinoISP). To configure the brown out detection level (BODLEVEL) to 4.3V you need to change the extended fuse to 0xfc. See a [fuse calculator](http://www.engbedded.com/fusecalc) for details, the Arduino nano is powered by the Atmega 328p.

I have fused the Arduino with following _avrdude_ command:

`avrdude -v -V -patmega328p -cavrisp -b19200 -P/dev/ttyUSB0 -D -F -Uefuse:w:0xfc:m`

## Using a DC/DC Converter
More sophisticated DC/DC converters can be used. They often provide undervoltage shutdown and additional nice features like short detection.

Although I have not measured it, I have not experienced Arduino problems with boards using [this regulator](https://www.mouser.ch/ProductDetail/580-OKI78SR5-1.5W36C).

## Using a Voltage Detector
There are plenty of simple 3pin voltage detectors available. The schematic and PCB could be extended to use such a device that will put the Arduino into reset when the necessary voltage is not supplied. This is the same as the Arduino does, just externally.
# Regulating 5v
The 5V is used for the input and control side of the board. It powers the Arduino and all of the TTL components. As the Arduino doesn't like voltages at the edge where it can operate (brown out), the regulated 5V need to be treated with care.
Some options are noted here.

## Using a cheap LM7805 Regulator
It is possible to use a [simple LM7805](https://en.wikipedia.org/wiki/78xx) regulator to obtain 5V from the input voltage. These regulators bypass the voltage if it drops below the minimum input level. I.e. if the input voltage slowly drops to 0V when the machine is turned off, the 5V will also slowly drop once the input drops below 6-7V.

![Voltage Drop](https://github.com/smyp/afterglow/blob/master/scopes/AG_SMD/creature_voltage_stop.png)

The Arduino doesn't like this. When operated at the critical levels around ~2.7V, it may behave in an unpredicted way and may (and will!) even corrupt its own memory, both flash and EEPROM. This will lead to a malfunctioning board!

Here is an excerpt from the [ATmega 328p datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061A.pdf) (section 26.2.3, Preventing Flash Corruption):
> Flash corruption can easily be avoided by following these design recommendations (one is sufficient):
> 1. Keep the AVR RESET active (low) during periods of in sufficient power supply voltage. This can be done 
by enabling the internal Brown-out Detector (BOD) if the operating voltage matches the detection level. If 
not, an external low VCC reset protection circuit can be used. If a reset occurs while a write operation is in progress, the write operation will be completed provided that the power supply voltage is sufficient.
> 2. Keep the AVR core in Power-down sleep mode during periods of low VCC. This will prevent the CPU from 
attempting to decode and execute instructions, effectively protecting the SPMCSR Register and thus the 
Flash from unintentional writes.

The solution is to change the [brown out detection](https://www.youtube.com/watch?v=G90Xd2ssxog) level of the Arduino from the default 2.7V to 4.3V. This will put the Arduino into reset as soon as the input voltage drops below 4.3V. The Arduino will be safe this way. 

Fusing the Arduino requires physical programmer access as the fuses cannot be changed through the Arduino bootloader.
You can read here how to [build your own ISP](https://www.arduino.cc/en/Tutorial/ArduinoISP). Alternatively just buy a readily available ISP programmer, e.g. from [Pololu](https://www.pololu.com/product/1300).

To configure the brown out detection level (BODLEVEL) to 4.3V you need to change the extended fuse to 0xfc. See a [fuse calculator](http://www.engbedded.com/fusecalc) for details, the Arduino nano is powered by the Atmega 328p. This can be don using the [avrdude](http://savannah.nongnu.org/projects/avrdude) software.

I have fused the Arduino with following _avrdude_ command on Linux:

`avrdude -v -V -patmega328p -cavrisp -b19200 -P/dev/ttyUSB0 -D -F -Uefuse:w:0xfc:m`

The fuses can be read like this:

`avrdude -v -V -patmega328p -cavrisp -b19200 -P/dev/ttyUSB0 -D -F -Uefuse:r:-:i`

When using _avrdude_ on Windows, the port command will look something like `-Pcom<serial port number>`.

| :boom: WARNING  :boom:            |
|:---------------------------|
| Also, when using these regulators, **you can easily damage the board when ground is left unconnected**! In this case the resulting voltage is far too high. When now the row input switches to ground, there is a path for this high voltage through the 74165 shift register U2, which often kills this chip. |

## Using a DC/DC Converter
More sophisticated DC/DC converters can be used. They often provide undervoltage shutdown and additional nice features like short detection.

Although I have not measured it, I have not experienced Arduino problems with boards using [this regulator](https://www.mouser.ch/ProductDetail/580-OKI78SR5-1.5W36C).

## Using a Voltage Detector
There are plenty of simple 3pin voltage detectors available. The schematic and PCB could be extended to use such a device that will put the Arduino into reset when the necessary voltage is not supplied. This is the same as the Arduino does, just externally.

[Example regulator](https://www.mouser.ch/datasheet/2/268/21434g-1180084.pdf).
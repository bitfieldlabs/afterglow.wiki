# v1.00
This is the very first prototype.

Some notable _features_:
* No 74HC595 _output enable_ pullup. This makes it quite unsafe for use.
* Configuration DIP Switch 4 unusable as it is connected to the Arduino nano LED pin
* Only one row and one column output connector

# v1.01
* Added 74HC595 output enable pullups
* Added all output connectors

# v1.02
SMD version by Marcus.

# v1.03
SMD version.
Some changes over last revision:
* Added column output 10k pulldown resistors
* Added 4.7V Zener diodes to column input as overvoltage protection
* Removed the 560Ohm MOSFET gate resistors - the UL2803 should easily be able to drive the gate
* Added a 0.2Ohm current measurement resistor to GND line
* Moved DIP switch to D8-D11 so that all switches can be used and the LED of the Arduino nano is kept free
* Removed the status LED, use the Arduino LED instead
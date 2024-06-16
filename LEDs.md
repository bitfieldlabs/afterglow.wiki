# Anti flickering LEDs
As any anti-flickering features (components) in the LEDs may interfere with the fast PWM operation, it is suggested to use the simplest possible LED lamps. The board has been tested with the cheapest China LEDs which contain only a LED (or two) plus a resistor.

![Cheap china LED](https://github.com/smyp/afterglow/blob/master/docu/images/china_led.jpg)

No significant flickering or other problems were observed with these. These are the LEDs featured in the [demo video](https://vimeo.com/249306605).

# Incandescents
The MOSFETs on the board are powerful enough to drive incandescent bulbs too. A test with all legacy bulbs shows a power consumption of about 0.1A at 18V per bulb when it is fully driven. However, it is **not recommended** to have more than half of the lamp matrix populated with incandescents.

![Afterglow 1.0 driving incandescent lamps](https://github.com/smyp/afterglow/blob/master/docu/images/pcb_v10_inc.jpg)


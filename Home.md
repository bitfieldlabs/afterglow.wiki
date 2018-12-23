![AFTERGLOW](https://github.com/smyp/afterglow/blob/master/artwork/afterglow.png)

**AFTERGLOW** is a WPC pinball machine extension board that aims at softening the hard light on/off transitions that result from replacing the original incandescent bulbs with LEDs.

The brain of the board is a [Arduino nano](https://store.arduino.cc/arduino-nano). It samples the original lamp matrix from the WPC Power Driver Board using two parallel to serial shift registers.

The basic principle involves resampling of the original lamp matrix signals at 4kHz. This allows for PWM LED dimming with 3 bits (8 brightness steps).

The resampled signal is output via serial to parallel shift registers and driven by 16 MOSFETs.

A [short video](https://vimeo.com/248579242) demonstrates the effect in my Whitewater pinball machine. Another video shows a [side-by-side comparison](https://vimeo.com/249306605) with the original WPC driver.

![Populated v1.1 PCB](https://github.com/smyp/afterglow/blob/master/docu/images/pcb_v11_poulated.jpg)

<span style="color:red font-size:20px">
Read the [Instructions](https://github.com/smyp/afterglow/wiki/Instructions) to install your Afterglow board!
</span>
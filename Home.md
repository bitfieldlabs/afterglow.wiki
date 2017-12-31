![AFTERGLOW](https://github.com/smyp/afterglow/blob/master/artwork/afterglow.png)

**AFTERGLOW** is a WPC pinball machine extension board that aims at softening the hard light on/off transitions that result in replacing the original incandescent bulbs with LEDs.

The brain of the board is a [Arduino nano](https://store.arduino.cc/arduino-nano). It samples the original lamp matrix from the WPC Power Driver Board using two parallel to serial shift registers.

The basic principle involves resampling of the original lamp matrix signals at 4kHz. This allow for PWM LED dimming with 3 bits (8 brightness steps).

The resampled signal is output via serial to parallel shift registers an driven by 16 MOSFETs.

A short video demonstrates the effect in my Whitewater pinball machine:
<iframe src="https://player.vimeo.com/video/248579242" width="640" height="360" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>

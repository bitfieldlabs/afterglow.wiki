# Replay Mode

The afterglow board can be run in replay mode. This is similar to the test mode, but instead of some test patterns the board replays a prerecorded lamp sequence. This can be useful for testing but it can also be used to have the afterglow board drive some decorative installation, e.g. an old playfield with the lamps still installed.

Here is a video of the replay mode: 

[![Replay mode demonstration video](https://i.vimeocdn.com/video/735247701_260x146.jpg)](https://vimeo.com/297542383)

## Boards v3.x

### Enabling Replay Mode

Replay mode is enabled by activating DIP switch S2.

### Recording Data

In order to start a new recording you need to power up the device with both switch S1 (test mode) and switch S2 (replay mode) active. The required flash memory will be prepared at startup, this may take some seconds. Afterwards recording is ready (status LED blinking quickly). The recording is started by deactivating switch 1 while keeping switch 2 active. The recording takes about two minutes, after that replay mode will be activated automatically.

### Dumping recorded data

#### Using the Afterglow Configuration Tool
The easiest way to download recorded data from the board is using the [Afterglow Configuration Tool](https://github.com/bitfieldlabs/afterglow/wiki/Configuration-Software).

#### Using picotool
You can download recorded data from your device to a file using (https://github.com/raspberrypi/picotool), which is likely already part of your raspberry pico toolchain installation:

`picotool save -r 0x10040000 0x103c4000 recording.bin`

Note that the device has to be put into BOOTSEL mode (firmware update mode) first by pressing the button SW2 and then powering the device.

This can be useful for debugging purposes or for flashing it for replay to other devices.

### Flashing pre-recorded data

You can flash pre-recorded data to your device using [picotool](https://github.com/raspberrypi/picotool):

`picotool load ripleys.bin -o 0x10040000`

Note that the device has to be put into BOOTSEL mode (firmware update mode) first by pressing the button SW2 and then powering the device.

Some example data can be found in the firmware's [replay folder](https://github.com/bitfieldlabs/afterglow/tree/master/afterglow_rp2040_firmware/replay). Make sure to unzip the data first!

## Boards v1.x and v2.x

### Enabling Replay Mode

To enable replay mode, both the test mode switch (S1) and the replay mode switch (S2) need to be active (see [test mode configuration description](https://github.com/smyp/afterglow/wiki/Instructions#Test-Mode-Configuration)). The firmware on the afterglow's Arduino needs to be compiled with the replay mode enabled and it needs to contain the recorded lamp data.

### Recording Data


The data can be recorded e.g. using [PinMAME](https://sourceforge.net/projects/pinmame/). There is a [patch](https://github.com/smyp/afterglow/blob/master/pinmame_replay/afterglow_replay_dump.patch) in this repository which dumps the data from pinmame. I have used it to dump attract mode data from various wpc machines.

### Compiling the Firmware

The recorded data must be stored in the data section in the [Arduino sketch](https://github.com/smyp/afterglow/blob/master/afterglow_arduino/afterglow_arduino.ino). There's a data variable called _kLampReplay_ which contains all recorded data:

`const AG_LAMP_SWITCH_t kLampReplay[] PROGMEM =`
`{`
`{7, 7, 0},   // +0.000s 0`
`{7, 7, 25}, {0, 5, 4}, {1, 4, 0}, {2, 1, 0}, {2, 5, 0}, {3, 1, 0}, {3, 5, 0}, {4, 3, 0}, {4, 5, 0}, {5, 2, 0}, `
`{5, 5, 0}, {0, 1, 2}, {1, 1, 0}, {1, 7, 0}, {6, 1, 0}, {7, 1, 0}, {0, 5, 4}, {0, 6, 0}, {1, 5, 0}, {2, 2, 0}, `
`{2, 6, 0}, {3, 2, 0}, {3, 5, 0}, {3, 6, 0}, {4, 5, 0}, {4, 6, 0}, {5, 3, 0}, {5, 5, 0}, {5, 6, 0}, {7, 5, 0}, `
`{0, 1, 3}, {0, 2, 0}, {1, 1, 0}, {1, 2, 0}, {1, 4, 0}, {2, 1, 0}, {2, 5, 0}, {3, 1, 0}, {4, 3, 0}, {5, 2, 0}, 
...
`

The firmware must be compiled with the replay mode enabled:

`#define REPLAY_ENABLED`
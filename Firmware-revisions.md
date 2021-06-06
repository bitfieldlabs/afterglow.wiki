# Firmware Revisions
This page summarizes the changes between firmware revisions

* **1.08** More robust timer setup. Fixes issues when all lamps are sometimes flickering after startup.
* **1.07** Pass-through mode when configuration switch 4 is active. Passes original column/row data through.
* **1.06** PWM frequency can be selected with configuration switch 3:  If the switch is off, the frequency is set to 4kHz. If the switch is active 2kHz will be used. This has an effect on brightness of the lamps as well as the smoothness of the fading.
* **1.05** Some test mode improvements
* **1.04** A watchdog guards the system. System is reset when stuck.
* **1.03** Replay mode
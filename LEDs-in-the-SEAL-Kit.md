Over the course of the last few days I ([@Ahsoka](https://github.com/Ahsoka/beskar)) have successfully created [a script](https://github.com/Ahsoka/beskar/blob/main/flash-leds.py) that can flash the LEDs exactly like in the initialization of [get_led_data12.m](https://github.com/Ahsoka/beskar/blob/main/legacy/get_led_data_12.m).  However, despite this accomplishment there are still **MAJOR** limitations in how we can control the LEDs.

### How Do We Control the LEDs?
The LEDs are controlled via digital channel `0` on `Port 0` — also referred to as `Line 0` — in the USB 6008 board (see [the schematic](https://github.com/Ahsoka/beskar/wiki/Detailed-Information-on-USB-6008OEM-Board#schematicpinout-of-usb-6008oem) for reference — `Line 0` is denoted by `P0.0` in the schematic).  Recall that digital channels can either be activated (meaning the channel is emitting 5V) or deactivated (meaning the channel is not emitting any voltage – 0V).  When `Line 0` is activated the LEDs do not flash (see below for how to activate `Line 0`).  When `Line 0` is deactivated the LEDs begin to flash indefinitely until `Line 0` is reactivated again (see below for how to deactivate `Line 0`).

**Activating `Line 0`**
```py
task.write(True)
```

**Deactivating `Line 0`**
```py
task.write(False)
```

### How Does LED Flashing Work?
Once the LEDs are activated they begin to flash in predetermined pattern that lasts roughly one minute long — throughout this document this phenomenon will be referred to as a "cycle."  A cycle can be initiated by deactivating `Line 0` (which is usually activated by default).  Once a cycle begins nothing short of unplugging the LEDs can stop the cycle.  After a cycle is completed the LED board checks `Line 0` to determine whether or not another cycle should be started.  As outlined earlier, if `Line 0` is deactivated (emitting 0V) then another cycle will begin and if `Line 0` is activated (emitting 5V) then the LEDs will stop flashing only **AFTER** the previous cycle has completed.

### Limitations in Controlling the LEDs
As can be deduced from above the current method of activating LEDs is extremely limiting, at least with regards to precise control of each LED.  It is not possible to precisely control the LEDs. Currently, we can only start a cycle and prevent a new cycle from starting.  However, this limitation might end up being of no concern to us anyway since the cycles are presumably designed specifically with our experiments in mind meaning there is no need for precise control over the LEDs.  As time progresses this page will be updated to reflect new developments in our understanding of controlling the LEDs including whether or not precise control over the LEDs is possible.
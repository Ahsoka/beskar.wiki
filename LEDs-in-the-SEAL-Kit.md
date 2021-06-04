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

Another important aspect in how the LED flashing works is what LEDs flash in each cycle and in what order.  Here's what I've learned so far.  There are two cycles in total.  When the LEDs first receive the signal to begin flashing the first cycle, which will be referred to as **Cycle 1**, will initiate. 
 **Cycle 1** can only ever be initiated once, as the first cycle.  After **Cycle 1** is initiated it can never be initiated again, unless the internal computer in LED box is reset; this can be done by unplugging the LED box.  After **Cycle 1** has completed (and assuming the signal to stop flash has been sent before the initiation of the second cycle) the second cycle, which will be referred to as **Cycle 2**, will be initiated once the signal to activate the flashing has been sent.  **Cycle 2** is the only cycle that occurs after **Cycle 1** is completed.

Consider this code to better understand how the cycles work:
```py
import nidaqmx
import time

# Assuming the LED box computer has been reset this is an accurate representation of how the cycles would occur
with nidaqmx.Task() as task:
    task.do_channels.add_do_chan('Dev1/port0/line0')
    task.write(False) # Initiate **Cycle 1**
    task.write(True) # Do not continue with another cycle once **Cycle 1** is completed
  
    time.sleep(70) # Wait until **Cycle 1** is done

    task.write(False) # Initiate **Cycle 2**, from here on out we can only activate **Cycle 2** unless we reset the LED computer
    task.write(True) # Do not continue with another cycle once **Cycle 2** is completed

    time.sleep(70) # Wait until **Cycle 2** is done

    task.write(False) # Initiate **Cycle 2**
    task.write(True) # Do not continue with another cycle once **Cycle 2** is completed

```


It might be useful to know which LEDs flash in each.  After some observation and data taking, here are the results:

<table>
<tr><th>Cycle 1</th><th>Cycle 2</th></tr>
<tr><td>

|Flash Number| Row | Column |
| ---------: | --- | ------ |
|1.  | 2 | 4 |
|2.  | 2 | 4 |
|3.  | 5 | 4 |
|4.  | 4 | 4 |
|5.  | 3 | 4 |
|6.  | 6 | 4 |
|7.  | 1 | 4 |
|8.  | 8 | 4 |
|9.  | 7 | 8 |
|10. | 2 | 8 |
|11. | 5 | 8 |
|12. | 4 | 8 |
|13. | 3 | 8 |
|14. | 6 | 8 |
|15. | 1 | 8 |
|16. | 8 | 8 |
|17. | 7 | 2 |
|18. | 2 | 2 |
|19. | 5 | 2 |
|20. | 4 | 2 |
|21. | 3 | 2 |
|22. | 6 | 2 |
|23. | 1 | 2 |
|24. | 8 | 2 |
|25. | 7 | 6 |
|26. | 2 | 6 |
|27. | 5 | 6 |
|28. | 4 | 6 |
|29. | 3 | 6 |
|30. | 6 | 6 |
|31. | 1 | 6 |
|32. | 8 | 6 |
|33. | 7 | 7 |
|34. | 2 | 7 |
|35. | 5 | 7 |
|36. | 4 | 7 |
|37. | 3 | 7 |
|38. | 6 | 7 |
|39. | 1 | 7 |
|40. | 8 | 7 |
|41. | 7 | 3 |
|42. | 2 | 3 |
|43. | 5 | 3 |
|44. | 4 | 3 |
|45. | 3 | 3 |
|46. | 6 | 3 |
|47. | 1 | 3 |
|48. | 8 | 3 |
|49. | 7 | 5 |
|50. | 2 | 5 |
|51. | 5 | 5 |
|52. | 4 | 5 |
|53. | 3 | 5 |
|54. | 6 | 5 |
|55. | 1 | 5 |
|56. | 8 | 5 |
|57. | 7 | 1 |
|58. | 2 | 1 |
|59. | 5 | 1 |
|60. | 8 | 5 |
|61. | 7 | 1 |
|62. | 6 | 1 |
|63. | 1 | 1 |
|64. | 8 | 1 |

</td><td>

| Flash Number | Row | Column |
| -----------: | --- | ------ |
|1.  | 7 | 4 |
|2.  | 7 | 4 |
|3.  | 2 | 4 |
|4.  | 5 | 4 |
|5.  | 4 | 4 |
|6.  | 3 | 4 |
|7.  | 6 | 4 |
|8.  | 1 | 4 |
|9.  | 8 | 4 |
|10. | 7 | 8 |
|11. | 2 | 8 |
|12. | 5 | 8 |
|13. | 4 | 8 |
|14. | 3 | 8 |
|15. | 6 | 8 |
|16. | 1 | 8 |
|17. | 8 | 8 |
|18. | 7 | 2 |
|19. | 2 | 2 |
|20. | 5 | 2 |
|21. | 4 | 2 |
|22. | 3 | 2 |
|23. | 6 | 2 |
|24. | 1 | 2 |
|25. | 8 | 2 |
|26. | 7 | 6 | 
|27. | 2 | 6 |
|28. | 5 | 6 |
|29. | 4 | 6 |
|30. | 3 | 6 |
|31. | 6 | 6 |
|32. | 1 | 6 |
|33. | 8 | 6 |
|34. | 7 | 7 |
|35. | 2 | 7 |
|36. | 5 | 7 |
|37. | 4 | 7 |
|38. | 3 | 7 |
|39. | 6 | 7 |
|40. | 1 | 7 |
|41. | 8 | 7 |
|42. | 7 | 3 |
|43. | 2 | 3 |
|44. | 5 | 3 |
|45. | 4 | 3 |
|46. | 3 | 3 |
|47. | 6 | 3 |
|48. | 1 | 3 |
|49. | 8 | 3 |
|50. | 7 | 5 |
|51. | 2 | 5 |
|52. | 5 | 5 |
|53. | 4 | 5 |
|54. | 3 | 5 |
|55. | 6 | 5 |
|56. | 1 | 5 |
|57. | 8 | 5 |
|58. | 7 | 1 |
|59. | 2 | 1 |
|60. | 5 | 1 |
|61. | 4 | 1 |
|62. | 3 | 1 |
|63. | 6 | 1 |
|64. | 1 | 1 |
|65. | 8 | 1 |
</td></tr> </table>

The results and discussion above all refer to the process of starting and stopping a single cycle at a time.  As mentioned above, if no signal to stop is sent a another cycle will initiate.  The results more than likely are the same in either situation but please be aware **this has not be observed to be the case** yet, as of this writing.  Due to time constraints, I will unfortunately be unable to determine whether in fact this is the case.

### Limitations in Controlling the LEDs
As can be deduced from above the current method of activating LEDs is extremely limiting, at least with regards to precise control of each LED.  It is not possible to precisely control the LEDs. Currently, we can only start a cycle and prevent a new cycle from starting.  However, this limitation might end up being of no concern to us anyway since the cycles are presumably designed specifically with our experiments in mind meaning there is no need for precise control over the LEDs.  As time progresses this page will be updated to reflect new developments in our understanding of controlling the LEDs including whether or not precise control over the LEDs is possible.
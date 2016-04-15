![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogRead.png)

**Snap! tab location**: Sensing tab.

This reporter block will report the latest analog value for the selected pin. Its value is normally "assigned" to a data block for use and read in a loop. A small delay is sometimes added to the loop to lessen the burden on the CPU. 

![](https://github.com/MrYsLab/s2aio/blob/master/images/examples/analogRead.png)

The data value may also be tested using a conditional block, e.g. If/Then.

![](https://github.com/MrYsLab/s2aio/blob/master/images/examples/analogRead2.png)

###Debugging Values 

(These values are reported for Snap! only - data validation for this block is not possible within Scratch)

| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 9-1 | The pin number specified is not an integer value |
| 9-2 | The pin number specified is not a valid analog pin number |
| 9-3 | The pin is not configured for analog input operation |




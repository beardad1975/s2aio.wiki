![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/noTone.png)

**Snap! tab location**: Sound tab.

This command block will stop tone generation on the selected pin if a tone is currently playing. It is normally used either if the [Tone](https://github.com/MrYsLab/s2aio/wiki/Tone) block was set with a duration of zero (continuous tone) or the end of the program has been reached and tone needs to be ended.

###Debugging Values
| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 6-1 | Pin Number Must Be Specified as an Integer
| 6-2 | Pin number is not valid
| 6-3 | Pin was not properly configured for Tone


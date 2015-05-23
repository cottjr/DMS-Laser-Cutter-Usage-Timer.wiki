Welcome to the DMS-Laser-Cutter-Usage-Timer wiki!

**This project was created for the Dallas Makerspace Laser Cutter(s).**

It allows end users to track their usage time, to more easily calculate usage payment due, and it allows laser committee maintainers to track laser tube usage (since the laser tube is an expensive consumable).

**Using the timer**

This timer counts cumulative time on the laser tube, and cumulative user time between presses of the blue button. Units are Hours:Minutes:Seconds.

**Backlight color indicates state:**

**Violet**
- booting up

**Blue**
- user time is zero, laser beam is off

**Red**
- Laser is firing

**Yellow**
- user time is > zero
- laser beam is off
- please pay and hit the blue button to clear user time

Note that this counts time the laser is actually firing, not elapsed time as we've been trained to read from the PC print driver. Hence, if you raster or use duty cycle cuts (ie. less than 100% power settings), you'll notice that this timer reports less time than the print driver. That's as intended, because tube life scales with beam time, not elapsed time. So go ahead and pay according to this usage timer.


**About the usage timer - a few extra tidbits for the maintenance crew.**

This timer uses the Arduino EEPROM module to save time count.  But it appears that Arduino flash only supports ~ 100,000 writes to any one location.  Until / unless somebody wants to mess with the code, there are currently 2 features to address this:

- the code only writes to flash every 5 minutes, or whenever there is non-zero user time and the blue button is pressed and it's been more than (I forget, maybe 20 seconds) since the last write.  Hence, up to 5 minutes of time will be lost anytime somebody hits the panic button during a cut and shuts the machine down

- at boot up (when the backlight is violet), you'll notice a count of the number of write cycles.  Perhaps in 3 or 5 years of heavy use the count will approach 100,000 cycles. Anyhow, whenever we notice the count getting too high, we can update the firmware to use another memory location, and start all over again, without swapping out the Arduino

**Two Separate Programs**

Note that one program is intended for daily use, and simply accumulates usage times.
The second program is intended for maintenance.  If / when it's time to replace the laser tube, this second program can be used to reset tube time to zero.
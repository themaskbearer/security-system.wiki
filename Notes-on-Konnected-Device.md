Sample command for setting up Konnected (from Python):
* k.put_settings([{"pin":2},{"pin":3}],[{"pin":1}],'secureToken','http://X.X.X.X:1234')

## Pin Configuration
The pins to specify don't line up with the zone markings on the PCB.  For my sensor, here is the zone to pin mapping:
* 1 - D1
* 2 - D2
* 3 - D5
* 4 - D6
* 5 - D7
* 6 - RX

So when setting up the Konnected device, you would need to specify the "D" values for the pins, and in the case of zone 6 with the RX pin, you can specify "9" and that will work.

Another thing to note about Zone 6/RX is that since it serves double duty as the serial line, it has a pull up attached to it.  I believe the uC uses TTL logic, so in order to pull the pin down to a level that is recognized as a low, a much lower resistor is needed (100 ohms seems work).  Based on some simple testing, it appears the effective resistance of the pull up is ~550 ohms.
* With 100 Ohm resistor, measured 5 mA, total resistance ~650 Ohms
* With 1 kOhm resistor, measured 2 mA, total resistance ~1650 Ohms
* With 220 Ohm resistor, measured 4.2 mA, total resistance ~785 Ohms
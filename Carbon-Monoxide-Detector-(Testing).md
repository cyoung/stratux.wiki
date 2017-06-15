## Notes for I2C Carbon Monoxide (MQ9 Gas) sensor and alarm.

Note from ForeFlight Dev team: ForeFlight currently does not process the GDL90 Maintenance Required flag in any way, so no tripping a CO alarm in ForeFlight. It'll have to be all local.

CO Sensor used: ADC121C_MQ9 from ControlEverything: https://www.controleverything.com/content/Gas?sku=ADC121C_I2CGAS_MQ9

Sensor as-assembled:
![](http://i.imgur.com/UlwLA9W.png)

Address 0x50 data 0x00 2 bytes, 12 bits for ppm.

Testing code:
> `import smbus`

> `import time`

> `bus = smbus.SMBus(1)`

> `# ADC121C_MQ9 address, 0x50(80)`

> `# Read data back from 0x00(00), 2 bytes`

> `data = bus.read_i2c_block_data(0x50, 0x00, 2)`

> `# Convert the data to 12-bits`

> `raw_adc = (data[0] & 0x0F) * 256 + data[1]`

> `ppm = (1000.0 / 4096.0) * raw_adc + 10`

> `# Output data to screen`

> `print "Carbon Monoxide Concentration : %.2f ppm" %ppm`

### Alarm Circuit:
Stealing GPIO 2 and 3, and the nearby ground (Pins 13/15 and 14) for this

Using a SPDT Switch as a "Silence alarm Switch"
GPIO 2 as a "CO ALARM" output (Normally low).
GPIO 3 as a "Silence Warning" output (Normally High).

Invert states when alarm is asserted (Pull alarm high and silence low).

Basic Diagram for wiring of 3.3v LED and Active Buzzer:
![](http://i.imgur.com/HxIrKMu.png)

This allows for a warning buzzer if Switch is still in silent when alarm is low and silence warning is high.

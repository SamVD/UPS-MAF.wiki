### Python and command line support for I2C

```
sudo apt-get install python-smbus
sudo apt-get install i2c-tools
```

### See what is on the bus:
```
i2cdetect -y 1

     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- 3c -- -- --
40: -- 41 -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

Devices on the I2C bus at hexadecimal addresses:
* 0x3c - 128x32 OLED Display 
* 0x41 - Texas Instruments INA260

### read from the INA260 using Python:

```python
#!/usr/bin/python

import smbus
import time
import struct

i2c_bus = smbus.SMBus(1)
i2c_address = 0x41
current_register = 0x01
voltage_register = 0x02

def read_ina260_register(register_number):
    # returns two bytes (a word), but as type int
    word = i2c_bus.read_word_data(i2c_address, register_number)
    first_byte = word >> 8
    second_byte = word & 0xFF
    string = '' + chr(first_byte) + chr(second_byte)
    count = struct.unpack("<h", string)[0]
    value = count * 0.00125
    return value

while True:
    voltage = read_ina260_register(voltage_register)
    current = read_ina260_register(current_register)
    print str(voltage) + "V\t" + str(current) + "A"
    time.sleep(1)
```

```
pi@raspberrypi:~ $ ./ina260.py
12.74125V       -0.8A
12.73625V       -0.7225A
12.7275V        -0.73875A
13.065V 2.0925A
13.11875V       1.9425A
13.14875V       1.84875A
```

The convention being used is a negative current when flowing from the battery, IE a discharge event, and positive current when flowing to the battery, IE a charge event.  To accomplish that the Proline UPS/Charger is connected to INA260 pins 1,2,3 IN+, and the battery is connected to INA pins 14,15,16 IN-.

See the INA260 [[Datasheet|http://www.ti.com/lit/ds/symlink/ina260.pdf]] and [[product page|http://www.ti.com/product/INA260]].
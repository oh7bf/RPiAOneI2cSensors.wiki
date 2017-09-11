# I2C sensor wiring board for Raspberry Pi

The HAT size board can be used to wire I2C chips on breakout boards, e.g. from Adafruit or Sparkfun, to Raspberry Pi GPIO connector. Only one 4P4C modular connector has been soldered. The protection zener diodes with 100 ohm resistors for GPIO SDA and SCL pins are on bottom left corner. The jumper and polyfuse on top left corner are for supplying 3.3 V from the modular connector. No wiring was done on the pads.

[[https://github.com/oh7bf/RPiAOneI2cSensors/blob/master/Images/20170902_172240.jpg|alt=RPiAOneI2cSensorsBoard1]]

Jumper wires soldered on the board. Here red is used for +3.3 V power supply, black for ground, yellow SDA and green for SCL. It maybe easier to use longer wires.

[[https://github.com/oh7bf/RPiAOneI2cSensors/blob/master/Images/20170910_211856.jpg|alt=RPiAOneI2cSensorsBoard2]]

Three I2C breakout boards fitted into 20-pin header. Pins have to match the wired +3.3 V supply, ground, SDA and SCL signals. Raspberry Pi maybe damaged due to wiring mistake.

[[https://github.com/oh7bf/RPiAOneI2cSensors/blob/master/Images/20170910_212232.jpg|alt=RPiAOneI2cSensorsBoard3]]
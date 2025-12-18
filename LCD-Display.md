## Overview

This project uses the following 2-line LCD display:

> Freenove I2C IIC LCD 1602 Module (FNK0079)

Tutorials and downloads for the display are available at the following URL, though they are not necessary for this weather station project:

[http://freenove.com/tutorial](http://freenove.com/tutorial)

## Wiring

The following connections should be made between the BME280 breakout board and the GPIO header on the Rasberry Pi:

| LCD | GPIO Pin Number | GPIO Pin Description |
| --- | --------------- | -------------------- |
| VDD | 2               | 5V Power             |
| SDA | 3               | SDA I2C              |
| SCK | 5               | SCL I2C              |
| VSS | 9               | Ground               |

__Notes:__
1. The above is correct for a Waveshare Raspberry Pi Zero WH but should be checked against the pin-out for the model being used


## Installing and Testing the LCD Display

- Follow the instructions in the "Install I2C and SQLite" section
- Complete the installation and wiring instructions, outlined above
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

- Update the configuration per the "Application Settings" section to set the bus number, the LCD address and the channel

### Run the One-Shot Test Script

Run the following script:

```bash
./scripts/device-tests/test-lcd.sh
```

The display should show the following:

```
Hello, world!
Raspberry Pi!
```

This will be displayed for a few seconds then the display will clear.

### Run the Looping Test Script


Run the following script:

```bash
./scripts/device-tests/test-lcd-loop.sh
```

The display should show the following:

```
Count: 0
Pi Weather Stn
```

The counter will increment at 1 second intervals until interrupted using CTRL-C. At the same time, the output to the terminal window will look something like this:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests

0: Line 1: Status True after 1 attempt(s)
0: Line 2: Status True after 1 attempt(s)
1: Line 1: Status True after 1 attempt(s)
1: Line 2: Status True after 1 attempt(s)
2: Line 1: Status True after 1 attempt(s)
2: Line 2: Status True after 1 attempt(s)
```

This indicates the count, the LCD display line number, whether the write to the LCD was successful and how many sttempts were needed to write to the display. If more than 1 attempt was required, that indicates an error occurred and retries were needed.

Leave it running for a few minutes to make sure the display doesn't begin showing gibberish.

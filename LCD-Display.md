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
- Follow the instructions in the "Configuration Script" section to set the bus number and the BME280 address
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

### Run the Test Script

Run the following script:

```bash
python3 ./scripts/test-lcd.sh
```

The display should show the following:

```
Hello, world!
Raspberry Pi!
```

This will be displayed for a few seconds then the display will clear.

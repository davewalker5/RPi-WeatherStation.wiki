## Overview

This project uses the following temperature, humidity and pressure sensor:

> DONGKER VEML7700 Environmental Light Sensor, DC 3.3V

## Wiring

The following connections should be made between the VEML7700 breakout board and the GPIO header on the Rasberry Pi:

| Serial Converter | GPIO Pin Number | GPIO Pin Description | Jumper Colour |
| ---------------- | --------------- | -------------------- | ------------- |
| 3V3              | 1               | 3V3 Power            | Red           |
| SDA              | 3               | SDA I2C              | Green         |
| SCL              | 5               | SCL I2C              | Yellow        |
| GND              | 9               | Ground               | Black         |

__Notes:__
1. The above is correct for a Waveshare Raspberry Pi Zero WH but should be checked against the pin-out for the model being used
2. Jumper colours are obviously up to the user!

With the wiring complete, follow the instructions in the "Configuration Script" section to configure the bus number and address.

## Installing and Testing the VEML7700

- Follow the instructions in the "Install I2C and SQLite" section
- Complete the installation and wiring instructions, outlined above
- Follow the instructions in the "Configuration Script" section to set the bus number and the BME280 address
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

### Chip Detection

Run the following script:

```bash
python3 ./scripts/test-veml.sh
```

### Read The VEML7700 Sensors

Run the "test-veml.sh":

```bash
python3 ./scripts/test-veml.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100

ID register: 0xC481 (expected 0xC481 or 0xD481)
ALS_CONF_0 before: 0x0001
ALS_CONF_0 after : 0x1800
ALS=  316  WHITE=  474
ALS=  342  WHITE=  520
ALS=  343  WHITE=  521
ALS=  259  WHITE=  391
```

It will continue reporting valuse until CTRL-C is used to interrupt it.

## Test the VEML7700 Wrapper

Run the "test-veml-wrapper.sh" script:

```bash
python3 ./scripts/device-tests/test-veml.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100

ID=0xC481, CONF=0x1800
ALS=  293  WHITE=  444  LUX≈   67.51
ALS=  293  WHITE=  445  LUX≈   67.51
ALS=  282  WHITE=  428  LUX≈   64.97
```

It will continue reporting valuse until CTRL-C is used to interrupt it.

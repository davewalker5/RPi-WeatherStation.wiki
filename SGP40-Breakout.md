## Overview

This project uses the following temperature, humidity and pressure sensor:

> Hailege SGP40 CO2 eCO2 TVOC Carbon Dioxide Sensor Formaldehyde Air Quality Monitoring Sensor

## Wiring

The following connections should be made between the BME280 breakout board and the GPIO header on the Rasberry Pi:

| SGP40 | GPIO Pin Number | GPIO Pin Description | Jumper Colour |
| ----- | --------------- | -------------------- | ------------- |
| VIN   | 1               | 3V3 Power            | Red           |
| SDA   | 3               | SDA I2C              | Green         |
| SCL   | 5               | SCL I2C              | Yellow        |
| GND   | 9               | Ground               | Black         |

__Notes:__
1. The above is correct for a Waveshare Raspberry Pi Zero WH but should be checked against the pin-out for the model being used
2. Jumper colours are obviously up to the user!

## Installing and Testing the SGP40

- Follow the instructions in the "Install I2C and SQLite" section
- Complete the installation and wiring instructions, outlined above
- Follow the instructions in the "Configuration Script" section to set the bus number and the BME280 address
- Install the sensiron VOC index globally:

```bash
sudo pip3 install sensirion-i2c-sgp4x
sudo pip3 install sensirion-gas-index-algorithm
```

- Installing globally means they are available to the weather service daemon without the need to create a Virtual Environment
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

## Sensor Read Test

Run the following script:

```bash
python3 ./scripts/test-sgp.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100
SGP40 Address    : 0x59
LCD Address      : 0x27
Sample Interval  : 60.0
Display Interval : 5.0

Bus = 1, Address = 89 (0x59)
Raw value: 65529, CRC: 10
```

## VOC Index Integration Test

Run the following script:

```bash
python3 ./scripts/test-sgp-voc.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/testsRPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100
SGP40 Address    : 0x59
LCD Address      : 0x27
Sample Interval  : 60.0
Display Interval : 5.0

Bus = 1, Address = 89 (0x59)
2025-12-06T08:31:09+00:00Z  SRAW: 30229  VOC Index:   0  Excellent
2025-12-06T08:31:10+00:00Z  SRAW: 30226  VOC Index:   0  Excellent
2025-12-06T08:31:11+00:00Z  SRAW: 30225  VOC Index:   0  Excellent
2025-12-06T08:31:12+00:00Z  SRAW: 30225  VOC Index:   0  Excellent
2025-12-06T08:31:13+00:00Z  SRAW: 30230  VOC Index:   0  Excellent
```

It will continue taking readings until interrupted with CTRL-C.

## SGP40 Wrapper Tests

Run the following script:

```bash
python3 ./scripts/test-sgp-wrapper.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/testsRPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100
SGP40 Address    : 0x59
LCD Address      : 0x27
Sample Interval  : 60.0
Display Interval : 5.0

2025-12-06T10:56:26+00:00Z  SRAW: 29845  VOC Index: 0  Assessment: Excellent  Rating: *****
2025-12-06T10:56:27+00:00Z  SRAW: 29848  VOC Index: 0  Assessment: Excellent  Rating: *****
2025-12-06T10:56:28+00:00Z  SRAW: 29850  VOC Index: 0  Assessment: Excellent  Rating: *****
```
It will continue taking readings until interrupted with CTRL-C.

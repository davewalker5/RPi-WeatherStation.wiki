## Overview

This project uses the following temperature, humidity and pressure sensor:

> DONGKER VEML7700 Environmental Light Sensor, DC 3.3V

## Wiring

The following connections should be made between the VEML7700 breakout board and the GPIO header on the Rasberry Pi:

| VEML | GPIO Pin Number | GPIO Pin Description |
| ---- | --------------- | -------------------- |
| 3V3  | 1               | 3V3 Power            |
| SDA  | 3               | SDA I2C              |
| SCL  | 5               | SCL I2C              |
| GND  | 9               | Ground               |

__Notes:__
1. The above is correct for a Waveshare Raspberry Pi Zero WH but should be checked against the pin-out for the model being used

## Installing and Testing the VEML7700

- Follow the instructions in the "Install I2C and SQLite" section
- Complete the installation and wiring instructions, outlined above
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

- Update the configuration per the "Application Settings" section to set the bus number, the VEML7700 address and the channel

## Chip Detection Test

Run the following script:

```bash
./scripts/device-tests/test-veml.sh
```

## Sensor Read Test

Run the following script:

```bash
./scripts/device-tests/test-veml.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests

ID register: 0xC481 (expected 0xC481 or 0xD481)
ALS_CONF_0 before: 0x0001
ALS_CONF_0 after : 0x1800
2025-12-06T08:19:05+00:00Z  ALS=  222  WHITE=  384
2025-12-06T08:19:06+00:00Z  ALS=  214  WHITE=  378
2025-12-06T08:19:07+00:00Z  ALS=  213  WHITE=  372
2025-12-06T08:19:08+00:00Z  ALS=  208  WHITE=  368
2025-12-06T08:19:09+00:00Z  ALS=  207  WHITE=  365
```

It will continue producing readings until interrupted using CTRL-C.

## VEML7700 Wrapper Test

Run the following script:

```bash
./scripts/device-tests/test-veml-wrapper.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests

ID=0xC481, CONF=0x1800
2025-12-06T08:22:27+00:00Z  ALS=   97  WHITE=  174  LUX≈   22.35
2025-12-06T08:22:28+00:00Z  ALS=   97  WHITE=  174  LUX≈   22.35
2025-12-06T08:22:29+00:00Z  ALS=   96  WHITE=  177  LUX≈   22.12
2025-12-06T08:22:30+00:00Z  ALS=   96  WHITE=  176  LUX≈   22.12
```

It will continue producing readings until interrupted using CTRL-C.

## Overview

This project uses the following temperature, humidity and pressure sensor:

> sb components BME280 I2C Temperature Humidity Pressure Sensor Breakout 3.3V

## Wiring

The following connections should be made between the BME280 breakout board and the GPIO header on the Rasberry Pi:

| BME280 | GPIO Pin Number | GPIO Pin Description | Jumper Colour |
| ------ | --------------- | -------------------- | ------------- |
| 3V3    | 1               | 3V3 Power            | Red           |
| SDA    | 3               | SDA I2C              | Green         |
| SCL    | 5               | SCL I2C              | Yellow        |
| GND    | 9               | Ground               | Black         |

__Notes:__
1. The above is correct for a Waveshare Raspberry Pi Zero WH but should be checked against the pin-out for the model being used
2. Jumper colours are obviously up to the user!

## Installing and Testing the BME280

- Follow the instructions in the "Install I2C and SQLite" section
- Complete the installation and wiring instructions, outlined above
- Follow the instructions in the "Configuration Script" section to set the bus number and the BME280 address
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

## Chip Detection Test

Run the following script:

```bash
python3 ./scripts/test-bme.sh
```

The output from the above command should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100

BME280 chip ID: 0x60  
```

## Read The BME280 Sensors

Run the following script:

```bash
python3 ./scripts/read-bme.sh
```

The output should look similar to the following:

```
PYTHONPATH       : RPi-WeatherStation/src:RPi-WeatherStation/tests
I2C Bus Number   : 1
BME280 Address   : 0x76
VEML7700 Address : 0x10
VEML7700 Gain    : 0.25
VEML7700 IT      : 100

READ-BME.PY

bus : 1                                                  
bme_addr : 0x76
                                                       
2025-12-03T17:35:58+00:00Z  T=24.35°C  P=1000.12 hPa  H=36.83%
```

## Test the BME280 Wrapper

Run the following script:

```bash
python3 ./scripts/read-bme.sh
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

2025-12-06T08:17:58+00:00Z T=20.28°C  P=986.77 hPa  H=41.38%
2025-12-06T08:17:59+00:00Z T=20.29°C  P=986.92 hPa  H=41.40%
2025-12-06T08:18:00+00:00Z T=20.29°C  P=986.81 hPa  H=41.40%
2025-12-06T08:18:01+00:00Z T=20.28°C  P=986.83 hPa  H=41.38%
2025-12-06T08:18:02+00:00Z T=20.29°C  P=986.81 hPa  H=41.41%
```

It will continue producing readings until interrupted using CTRL-C.

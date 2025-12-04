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
- Clone the RPi-WeatherStation repository:

```bash
git clone git@github.com:davewalker5/RPi-WeatherStation.git
```

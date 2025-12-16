## Overview

The "config.sh" script in the scripts folder sets the environment required to run the Python scripts, as follows:


| Variable              | Default   | Description                         | Related Wiki Section                                                                                    |
| --------------------- | --------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
| PI_HOSTNAME           | weatherpi | Hostname for the Pi                 | [Weather Service Script](https://github.com/davewalker5/RPi-WeatherStation/wiki/Weather-Service-Script) |
| PI_PORT               | 8080      | Port number for the weather service | [Weather Service Script](https://github.com/davewalker5/RPi-WeatherStation/wiki/Weather-Service-Script) |
| BUS_NUMBER            | 1         | I2C bus number                      | [Install I2C and SQLite](https://github.com/davewalker5/RPi-WeatherStation/wiki/Install-I2C-and-SQLite) |
| MUX_ADDR              | 0x70      | Multiplexer address                 | [Install I2C and SQLite](https://github.com/davewalker5/RPi-WeatherStation/wiki/Install-I2C-and-SQLite) |
| BME_ADDR              | 0x76      | BME280 address                      | [BME280 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/BME280-Breakout)               |
| BME_CHANNEL           | 5         | BME280 multiplexer channel          | [BME280 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/BME280-Breakout)               |
| VEML_ADDR             | 0x10      | VEML7700 address                    | [VEML7700 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/VEML7700-Breakout)           |
| VEML_CHANNEL          | 6         | VEML7700 multiplexer channel        | [VEML7700 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/VEML7700-Breakout)           |
| VEML_GAIN             | 0.25      | Gain (light sensor sensitivity)     | [VEML Logger Script](https://github.com/davewalker5/RPi-WeatherStation/wiki/VEML7700-Logger-Script)     |
| VEML_INTEGRATION_TIME | 100       | Integration time, ms                | [VEML Logger Script](https://github.com/davewalker5/RPi-WeatherStation/wiki/VEML7700-Logger-Script)     |
| SGP_ADDR              | 0x59      | SGP40 address                       | [SGP40 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/SGP40-Breakout)                 |
| SGP_CHANNEL           | 7         | SGP40 multiplexer channel           | [SGP40 Breakout](https://github.com/davewalker5/RPi-WeatherStation/wiki/SGP40-Breakout)                 |
| LCD_ADDR              | 0x27      | BME280 address                      | [LCD Display](https://github.com/davewalker5/RPi-WeatherStation/wiki/LCD-Display)                       |
| LCD_CHANNEL           | 4         | LCD multiplexer channel             | [LCD Display](https://github.com/davewalker5/RPi-WeatherStation/wiki/LCD-Display)                       |

## Bus Number, Device Addresses and Channel Numbers

### Without a Multiplexer

The bus number and addresses can be determined using the following command in a terminal on the Pi:

```bash
sudo i2cdetect -y <bus-number>
```

Try values for 0 and 1 for the <bus-number>. One of them will return an error and the 
other will return output similar to the following:

```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- -- 
10: 10 -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- 27 -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- 76 --      
```

Update the BUS_NUMBER and the addresses in config.sh to reflect the bus number that returned a value and the values returned by the detection. Set MUX_ADDR and the channel numbers to blank e.g.:

```
MUX_ADDR=
```

Note that the SGP40 doesn't respond to an I2C scan and so won't be listed.

### With a Multiplexer

This project uses the following I2C hub and multiplexer:

> Grove - 8 Channel I2C Hub (TCA9548A), I2C Multiplexer

The bus number and multiplexer address can be determined using the following command in a terminal on the Pi:

```bash
sudo i2cdetect -y <bus-number>
```

Try values for 0 and 1 for the <bus-number>. One of them will return an error and the 
other will return output similar to the following:

```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: 70 -- -- -- -- -- -- -- 
```

Only one address is populated and that is the address for the multiplexer itself. Update the MUX_ADDR variable in the configuration script then run the following script to scan the MUX channels:

```bash
./scripts/device-tests/scan-mux.sh
```

The output should look similar to the following:

```
TCA9548A I2C MUX scan

Channel 0: 0x70
Channel 1: 0x70
Channel 2: 0x70
Channel 3: 0x70
Channel 4: 0x27, 0x70
Channel 5: 0x70, 0x76
Channel 6: 0x10, 0x70
Channel 7: 0x70
```

The multiplexer address appears on every line and for lines with 2 entries the second address is for the device connected to that channel. Note that the SGP40 doesn't respond to an I2C scan and so won't be listed.
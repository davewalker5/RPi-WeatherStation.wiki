## Overview

This project uses the following temperature, humidity and pressure sensor:

> sb components BME280 I2C Temperature Humidity Pressure Sensor Breakout 3.3V


## Installation

### Package Installations

To use the card and enable data persistence using SQLite, the following packages should be installed:

```bash
sudo apt install i2c-tools
sudo apt install sqlite3
```

However, with no WiFi connection the .deb file needs to be downloaded from a suitable source and transferred manually via the Pi's SD card:

- libi2c0_4.2-1+b1_armhf.deb
- i2c-tools_4.2-1+b1_armhf.deb
- libsqlite3-0_3.40.1-2+deb12u2_armhf.deb
- sqlite3_3.40.1-2+deb12u2_armhf.deb

See the section on "Offline Package Installation" for details.

Once the packages are installed, enasure I2C is enabled in config:

```bash
sudo raspi-config
```

Then enable I2C in "Interfacing Options" and reboot the Pi.

### Installation Checks

Check that I2C kernel modules are loaded:

```bash
lsmod | grep i2c
```

This should produce the following output

```
i2c_bcm2835
i2c_dev
```

Next, check that the I2C device file exists

```bash
ls -l /dev/i2c-*
```

You should see:

```
/dev/i2c-<n>
```

Where _&lt;n&gt;_ is either 0 or 1.

## Wiring

The following connections should be made between the BME280 breakout board and the GPIO header on the Rasberry Pi:

| Serial Converter | GPIO Pin Number | GPIO Pin Description |
| ---------------- | --------------- | -------------------- |
| 3V3              | 1               | 3V3 Power            |
| SCL              | 5               | SCL1 I2C             |
| SOA              | 3               | SDA1 I2C             |
| GND              | 9               | Ground               |

__Notes:__
1. The above is correct for an 2011 Raspberry Pi but should be checked against the pin-out for the model being used

The following images illustrate this wiring using the following colour-coded jumpers:

| Pin | Colour |
| --- | ------ |
| 3V3 | Red    |
| SCL | Yellow |
| SDA | Green  |
| GND | Black  |

![BME280 Wiring](https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/bme280-wiring.jpg)

![GPIO Wiring](https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/bme280-to-gpio-wiring.jpg)

With the wiring complete, scan the bus for devices:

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
70: -- -- -- -- -- -- 76 --      
```

## Testing the BME280

### Chip Detection

Complete the installation and wiring instructions, outlined below, then edit the following python script, from the "src" folder, to set the bus number and address, and run it:

```bash
python3 test-bme-chip.py
```

The script can be transferred to the Pi over the serial connection using the instructions in the "Serial Connection" section. The output from the above command should look similar to the following:

```
BME280 chip ID: 0x60  
```

### Read The BME280 Sensors

Assuming this works, edit the following python script, from the "src" folder, to set the bus number and address, and run it:

```bash
python3 read-bme280.py
```

The output should look similar to the following:

```
Temperature: 22.11 °C                               
Pressure:    997.32 hPa                             
Humidity:    52.59 % 
```

### Run the BME Logger

Run the following python script from the "src" folder:

```bash
python3 bme280-logger.py --bus <bus> --addr <addr> -db "/path/to/sqlite/db"
```

The bus number and address are identified during installation and testing of the BME280 breakout board, as described below. The "/path/to/sqlite/db" should be the path to the SQLite database where the data is to be logged. That database does not need to be created ahead of time.

Allow it to run for a few minutes. The output should look similar to the following:

```
Logging to /path/to/sqlite/db (table `readings`) every 60.0s on bus 0 addr 0x76. Ctrl-C to stop.
2025-10-01T07:54:40Z  T=22.34°C  P=997.32 hPa  H=52.15%
2025-10-01T07:55:41Z  T=22.36°C  P=997.30 hPa  H=52.14%
2025-10-01T07:56:41Z  T=22.33°C  P=997.32 hPa  H=51.82%
```

Press CTRL-C to stop then run the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM readings ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
38|2025-10-01T07:56:41Z|22.33|997.315234375|51.8212890625|0|0x76
37|2025-10-01T07:55:41Z|22.36|997.3|52.1435546875|0|0x76
36|2025-10-01T07:54:40Z|22.34|997.32296875|52.1533203125|0|0x76
```
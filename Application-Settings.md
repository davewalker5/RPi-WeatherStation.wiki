## Overview

### General Settings

The "appsettings.json" file in the data folder holds the configuration for the weather station, as follows:

| Variable         | Default | Description                                                            |
| ---------------- | ------- | ---------------------------------------------------------------------- |
| hostname         | 0.0.0.0 | Hostname on which the API listens for connections                      |
| port             | 8080    | Port number for the API                                                |
| sample_interval  | 60      | Sampling interval (seconds) for the weather service and logger scripts |
| display_interval | 5       | Interval at which values are shown on the LCD display, in seconds      |
| bus_number       | 1       | I2C bus number                                                         |
| retention        | 0       | Data retention period in minutes                                       |
| devices          | -       | A dictionary of per-device settings                                    |

### Per-Device Settings

Each entry in the "devices" section contains the following device configuration properties:

| Variable        | Description                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------- |
| address         | Hex string representing the I2C address for the device                                       |
| channel         | MUX channel number, if the device is connected via a multiplexer (see below)                 |
| use_write_quick | Use write_quick() (true) or read_byte() (false) method to check for the presence of a device |
| initial_state   | Initial state for the device                                                                 |

The names of the entries in the dictionary should be the supported device names, defined in the DeviceType enumeration.

The initial state  should be set as follows:

| Value | Description                                                                                     |
| ----- | ----------------------------------------------------------------------------------------------- |
| true  | Readings will be collected from the sensor or information sent to the LCD display on startup    |
| false | The device will be configured but not used until the device control API is used to switch it on |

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
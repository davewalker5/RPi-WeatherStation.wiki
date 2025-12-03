The "config.sh" script in the scripts folder sets the environment required to run the Python scripts, as follows:


| Variable              | Default                                                           | Description                     | Related Wiki Section   |
| --------------------- | ----------------------------------------------------------------- | ------------------------------- | ---------------------- |
| BUS_NUMBER            | 1                                                                 | I2C bus number                  | Install I2C and SQLite |
| BME_ADDR              | 0x76                                                              | BME280 address                  | BME280 Breakout        |
| VEML_ADDR             | 0x10                                                              | VEML7700 address                | VEML7700 Breakout      |
| VEML_GAIN             | 0.25                                                              | Gain (light sensor sensitivity) | VEML Logger Script     |
| VEML_INTEGRATION_TIME | Integration time (light collection time to produce a reading), ms | VEML Logger Script              |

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
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- 76 --      
```

Update the BUS_NUMBER and the addresses in config.sh to reflect the bus number that returned a value and the values returned by the detection.

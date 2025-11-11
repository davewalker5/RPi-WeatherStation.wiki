The "config.sh" script in the scripts folder sets the environment required to run the Python scripts. This includes the bus number and address for the BME breakout card:

```
export BUS_NUMBER=0
export ADDR=0x76
```

To set these values, ensure the BME280 breakout card is connected to the Raspberry Pi then enter the following command in a terminal on the Pi:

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

Update the BUS_NUMBER and ADDR in config.sh to reflect the bus number that returned a value and the value returned by the detection.

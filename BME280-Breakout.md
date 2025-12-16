
## Overview

The BME Logger is a Python script that reads the BME280 sensors at specified intervals, reports the results to the terminal window running the application and writes them to a SQLite database.

Supported command line arguments are:

| Argument      | Default      | Description                                                   |
| ------------- | ------------ | ------------------------------------------------------------- |
| --db          | ./weather.db | Path to the SQLite database                                   |
| --retention   | 0            | Data retention period in minutes, 0 to keep data indefinitely |
| --interval    | 60           | Sampling interval in seconds                                  |
| --bus         | 0            | I2C bus number                                                |
| --mux-addr    | 0x70         | Multiplexer address                                           |
| --bme-addr    | 0x76         | BME280 I2C address                                            |
| --bme-channel | 5            | BME280 multiplexer channel                                    |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

## Running the Script

To run the script, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-bme-logger.sh
```

The output from the script should look similar to the following:

```
BME-LOGGER.PY

db : /home/dave/Development/Projects/RPi-WeatherStation/data/weather.db
retention : 43200
interval : 60.0
bus : 0
bme_addr : 0x76
once : False

2025-11-16T09:29:38+00:00Z  T=21.12°C  P=1006.58 hPa  H=53.87%
2025-11-16T09:30:39+00:00Z  T=21.07°C  P=1006.59 hPa  H=53.91%
2025-11-16T09:31:39+00:00Z  T=21.07°C  P=1006.61 hPa  H=54.03%
```

Press CTRL-C to stop.

## Querying the SQLite Database

To list readings that have been written to the database on the terminal, use the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM BME280_READINGS ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
38|2025-10-01T07:56:41Z|22.33|997.315234375|51.8212890625|0|0x76
37|2025-10-01T07:55:41Z|22.36|997.3|52.1435546875|0|0x76
36|2025-10-01T07:54:40Z|22.34|997.32296875|52.1533203125|0|0x76
```
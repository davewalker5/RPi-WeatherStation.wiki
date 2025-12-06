## Overview

The SGP Logger is a Python script that reads the SGP40 sensors at 1 second intervals to comply with the Sensiron VOC algorithm's requirements but reporting the results to the terminal window running the application and writing them to a SQLite database at user-specified intervals.

Supported command line arguments are:

| Argument    | Default      | Description                      |
| ----------- | ------------ | -------------------------------- |
| --db        | ./weather.db | Path to the SQLite database      |
| --retention | 43200        | Data retention period in minutes |
| --interval  | 60           | Reporting interval in seconds    |
| --bus       | 0            | I2C bus number                   |
| --sgp-addr  | 59           | SGP40 I2C address                |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

## Running the Script

To run the script, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-sgp-logger.sh
```

The output from the script should look similar to the following:

```
SGP-LOGGER.PY

db : /home/dave/Development/Projects/RPi-WeatherStation/data/weather.db
retention : 43200
interval : 60
bus : 1
sgp_addr : 0x59
once : False

2025-12-06T09:04:52+00:00Z  SRAW: 30756  VOC Index: 0   Excellent
2025-12-06T09:05:54+00:00Z  SRAW: 30776  VOC Index: 39   Excellent
2025-12-06T09:06:56+00:00Z  SRAW: 30773  VOC Index: 96   Good
```

Press CTRL-C to stop.

## Querying the SQLite Database

To list readings that have been written to the database on the terminal, use the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM SGP40_READINGS ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
9|2025-12-06T09:10:55+00:00Z|30624|0|Excellent|1|0x59
8|2025-12-06T09:09:00+00:00Z|30684|109|Good|1|0x59
7|2025-12-06T09:07:58+00:00Z|30721|107|Good|1|0x59
6|2025-12-06T09:06:56+00:00Z|30773|96|Good|1|0x59
5|2025-12-06T09:05:54+00:00Z|30776|39|Excellent|1|0x59
```
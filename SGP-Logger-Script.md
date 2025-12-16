## Overview

The SGP Logger is a Python script that reads the SGP40 sensors at 1 second intervals to comply with the Sensiron VOC algorithm's requirements but reporting the results to the terminal window running the application and writing them to a SQLite database at user-specified intervals.

Supported command line arguments are:

| Argument      | Default      | Description                                                   |
| ------------- | ------------ | ------------------------------------------------------------- |
| --db          | ./weather.db | Path to the SQLite database                                   |
| --retention   | 0            | Data retention period in minutes, 0 to keep data indefinitely |
| --interval    | 60           | Reporting interval in seconds                                 |
| --bus         | 0            | I2C bus number                                                |
| --mux-addr    | 0x70         | Multiplexer address                                           |
| --sgp-addr    | 59           | SGP40 I2C address                                             |
| --sgp-channel | 7            | BME280 multiplexer channel                                    |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

## Running the Script

To run the script, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-sgp-logger.sh
```

The output from the script should look similar to the following:

```
SGP-LOGGER.PY

db : /path/to/weather.db
retention : 0
interval : 60
bus : 1
mux_addr : 0x70
sgp_addr : 0x59
sgp_channel : 7
once : False

2025-12-06T10:57:26+00:00Z  SRAW: 29851  VOC Index: 0  Assessment: Excellent  Rating: *****
2025-12-06T10:58:28+00:00Z  SRAW: 29864  VOC Index: 41  Assessment: Excellent  Rating: *****
2025-12-06T10:59:30+00:00Z  SRAW: 29857  VOC Index: 97  Assessment: Good  Rating: ****
2025-12-06T11:00:32+00:00Z  SRAW: 29890  VOC Index: 96  Assessment: Good  Rating: ****
2025-12-06T11:01:34+00:00Z  SRAW: 29914  VOC Index: 97  Assessment: Good  Rating: ****
2025-12-06T11:02:37+00:00Z  SRAW: 29923  VOC Index: 98  Assessment: Good  Rating: ****
```

Quality is presented as a star-rating, from 1-5 stars. Press CTRL-C to stop.

## Querying the SQLite Database

To list readings that have been written to the database on the terminal, use the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM SGP40_READINGS ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
6|2025-12-06T11:02:37+00:00Z|29923|98|Good|****|1|0x59
5|2025-12-06T11:01:34+00:00Z|29914|97|Good|****|1|0x59
4|2025-12-06T11:00:32+00:00Z|29890|96|Good|****|1|0x59
3|2025-12-06T10:59:30+00:00Z|29857|97|Good|****|1|0x59
2|2025-12-06T10:58:28+00:00Z|29864|41|Excellent|*****|1|0x59
```
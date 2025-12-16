
## Overview

The VEML Logger is a Python script that reads the VEML7700 sensors at specified intervals, reports the results to the terminal window running the application and writes them to a SQLite database.

Supported command line arguments are:

| Argument              | Default      | Description                                                       |
| --------------------- | ------------ | ----------------------------------------------------------------- |
| --db                  | ./weather.db | Path to the SQLite database                                       |
| --retention           | 0            | Data retention period in minutes, 0 to keep data indefinitely     |
| --interval            | 60           | Sampling interval in seconds                                      |
| --bus                 | 0            | I2C bus number                                                    |
| --mux-addr            | 0x70         | Multiplexer address                                               |
| --veml-addr           | 0x10         | VEML7700 I2C address                                              |
| --veml-channel        | 6            | VEML7700 multiplexer channel                                      |
| --veml-gain           | 0.25         | Gain (light sensor sensitivity)                                   |
| --veml-integration-ms | 100          | Integration time (light collection time to produce a reading), ms |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

## Running the Script

To run the script, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-veml-logger.sh
```

The output from the script should look similar to the following:

```
VEML-LOGGER.PY

db : /path/to/weather.db
retention : 0
interval : 60.0
bus : 1
mux_addr : 0x70
veml_addr : 0x10
veml_channel : 6
veml_gain : 0.25
veml_integration_ms : 100
once : False

2025-11-16T09:25:53+00:00Z  Gain=0.25  Integration Time=100 ms  ALS=74  White=222  Illuminance=17.05 lux
2025-11-16T09:26:54+00:00Z  Gain=0.25  Integration Time=100 ms  ALS=74  White=220  Illuminance=17.05 lux
```

Press CTRL-C to stop.

## Querying the SQLite Database

To list readings that have been written to the database on the terminal, use the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM VEML7700_READINGS ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
13|2025-11-16T09:26:54+00:00Z|74|220|17.0496|0.25|100|0|0x10|0
12|2025-11-16T09:25:53+00:00Z|74|222|17.0496|0.25|100|0|0x10|0
11|2025-11-16T09:13:12+00:00Z|61|151|14.0544|0.25|100|0|0x10|0
10|2025-11-16T09:12:11+00:00Z|44|78|10.1376|0.25|100|0|0x10|0
9|2025-11-16T09:01:49+00:00Z|44|78|10.1376|0.25|100|0|0x10|0
```
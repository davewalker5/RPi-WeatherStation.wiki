
## Overview

The BME Logger is a Python script that reads the BME sensors at specified intervals, reports the results to the terminal window running the application and writes them to a SQLite database.

Supported command line arguments are:

| Argument   | Default     | Description                                  |
| ---------- | ----------- | -------------------------------------------- |
| --db       | ./bme280.db | Path to the SQLite database                  |
| --table    | readings    | Name of the table to write readings to       |
| --interval | 60          | Sampling interval in seconds                 |
| --bus      | 0           | I2C bus number (0 or 1 on a Raspberry Pi 1B) |
| --addr     | 0x76        | I2C address (0x76 or 0x77)                   |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

## Running the Script

To run the script, first update the configuration per the instructions under "Configuration Script", then open a terminal window and cd to the working copy of the project. Review the content of the "run-bme-logger.sh" script and make sure the paramters are correct, then run the following command:

```bash
./scripts/run-bme-logger.sh
```

The output from the script should look similar to the following:

```
Logging to /path/to/sqlite/db (table `readings`) every 60.0s on bus 0 addr 0x76. Ctrl-C to stop.
2025-10-01T07:54:40Z  T=22.34°C  P=997.32 hPa  H=52.15%
2025-10-01T07:55:41Z  T=22.36°C  P=997.30 hPa  H=52.14%
2025-10-01T07:56:41Z  T=22.33°C  P=997.32 hPa  H=51.82%
```

Press CTRL-C to stop.

## Querying the SQLite Database

To list readings that have been written to the database on the terminal, use the following:

```bash
sqlite3 /path/to/sqlite/db 'SELECT * FROM readings ORDER BY id DESC LIMIT 5;'
```

Where "/path/to/sqlite/db" should be the path to the SQLite database where the data has been logged. The output should look similar to this:

```
38|2025-10-01T07:56:41Z|22.33|997.315234375|51.8212890625|0|0x76
37|2025-10-01T07:55:41Z|22.36|997.3|52.1435546875|0|0x76
36|2025-10-01T07:54:40Z|22.34|997.32296875|52.1533203125|0|0x76
```
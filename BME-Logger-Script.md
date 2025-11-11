The BME Logger is a Python script that reads the BME sensors at specified intervals, reports the results to the terminal window running the application and writes them to a SQLite database.

Supported command line arguments are:

| Argument   | Default     | Description                                  |
| ---------- | ----------- | -------------------------------------------- |
| --db       | ./bme280.db | Path to the SQLite database                  |
| --interval | 60          | Sampling interval in seconds                 |
| --bus      | 0           | I2C bus number (0 or 1 on a Raspberry Pi 1B) |
| --addr     | 0x76        | I2C address (0x76 or 0x77)                   |
| --table    | readings    | Name of the table to write readings to       |

If the --once command line argument is specified, the script will take one reading, write it to the database, report it and exit. Otherwise, it will enter a loop until interrupted.

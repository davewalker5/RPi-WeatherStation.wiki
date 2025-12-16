## Overview

The Weather Service is a Python script that presents a simple web service that can be used to retrieve readings from the sensors in JSON format. A background thread also queries the sensors and writes results to a SQLite database at intervals.

Supported command line arguments are:

| Argument              | Default      | Description                                                       |
| --------------------- | ------------ | ----------------------------------------------------------------- |
| --db                  | ./weather.db | Path to the SQLite database                                       |
| --retention           | 0            | Data retention period in minutes, 0 to keep data indefinitely     |
| --sample-interval     | 60           | Sampling interval in seconds                                      |
| --bus                 | 0            | I2C bus number                                                    |
| --mux-addr            | 0x70         | Multiplexer address                                               |
| --bme-addr            | 0x76         | BME280 I2C address                                                |
| --bme-channel         | 5            | BME280 multiplexer channel                                        |
| --veml-addr           | 0x10         | VEML7700 I2C address                                              |
| --veml-channel        | 6            | VEML7700 multiplexer channel                                      |
| --veml-gain           | 0.25         | Gain (light sensor sensitivity)                                   |
| --veml-integration-ms | 100          | Integration time (light collection time to produce a reading), ms |
| --sgp-addr            | 0x59         | SGP40 I2C address                                                 |
| --sgp-channel         | 7            | SGP40 multiplexer channel                                         |
| --lcd-addr            | 0x27         | LCD display I2C address                                           |
| --lcd-channel         | 4            | LCD multiplexer channel                                           |
| --display-interval    | 5            | Display update interval in seconds                                |
| --no-lcd              | -            | Suppress output to the LCD display                                |
| --host                | 0.0.0.0      | Bind address for the service. 0.0.0.0 exposes it on the LAN       |
| --port                | 8080         | Port to listen on                                                 |

The following endpoints are supported:

| Endpoint    | Description                                                         |
| ----------- | ------------------------------------------------------------------- |
| /api/health | Show the health of the service                                      |
| /api/bme    | Show the latest BME280 readings captured by the background sampler  |
| /api/veml   | Show the latest VEML770 readings captured by the background sampler |
| /api/sgp    | Show the latest SGP40 readings captured by the background sampler   |

## LCD Display

By default, readings are output to the LCD display at intervals (default 5s) in the following order:

- Temperature
- Pressure
- Humidity
- Illuminance
- Air quality

The --no-lcd argument can be used to suppress output to the LCD.

## Example Output

To run the service, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-weather-service.sh
```

Using a machine with access to the network to which the Pi is connected, or from the Pi itself, run the following commands to test the service, amending the port to the one on which the service is listening and replacing &lt;pi&gt; to the host name or IP address for the Pi on the local network.

### Health Check

```bash
curl http://<pi>:8080/api/health
```

Example output is:

```json
{"status":"ok","time":"2025-11-11T10:10:51Z"}
```

### Latest BME280 Sensor Readings

```bash
curl http://<pi>:8080/api/bme
```

Example output is:

```
{"time_utc":"2025-11-11T10:15:01Z","temperature_c":21.19,"pressure_hpa":999.11,"humidity_pct":52.1}
```

### Latest VEML7700 Sensor Readings

```bash
curl http://<pi>:8080/api/veml
```

Example output is:

```
{"time_utc":"2025-11-16T09:20:50+00:00Z","gain":0.25,"integration_time_ms":100,"als":67,"white":181,"illuminance_lux":15.44}
```

### Latest SGP Sensor Readings

```bash
curl http://<pi>:8080/api/sgp
```

Example output is:

```
{"time_utc":"2025-12-06T11:07:37+00:00Z","sraw":29825,"voc_index":0,"voc_label":"Excellent","voc_rating":"*****"}
```

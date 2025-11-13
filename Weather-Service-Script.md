## Overview

The Weather Service is a Python script that presents a simple web service that can be used to retrieve readings from the sensors in JSON format. A background thread also queries the sensors and writes results to a SQLite database at intervals.

Supported command line arguments are:

| Argument    | Default      | Description                                                 |
| ----------- | ------------ | ----------------------------------------------------------- |
| --db        | ./weather.db | Path to the SQLite database                                 |
| --retention | 43200        | Data retention period in minutes                            |
| --interval  | 60           | Sampling interval in seconds                                |
| --bus       | 0            | I2C bus number (0 or 1 on a Raspberry Pi 1B)                |
| --bme-addr  | 0x76         | I2C address (0x76 or 0x77)                                  |
| --host      | 0.0.0.0      | Bind address for the service. 0.0.0.0 exposes it on the LAN |
| --port      | 8080         | Port to listen on                                           |

The following endpoints are supported:

| Endpoint    | Description                                                        |
| ----------- | ------------------------------------------------------------------ |
| /api/health | Show the health of the service                                     |
| /api/bme    | Show the latest BME280 readings captured by the background sampler |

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

### Latest BME Sensor Readings

```bash
curl http://<pi>:8080/api/bme
```

Example output is:

```
{"time_utc":"2025-11-11T10:15:01Z","temperature_c":21.19,"pressure_hpa":999.11,"humidity_pct":52.1}
```

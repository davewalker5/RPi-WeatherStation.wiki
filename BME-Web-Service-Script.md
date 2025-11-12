## Overview

The BME Web Service is a Python script that presents a simple web service that can be used to retrieve readings from the BME sensors in JSON format. A background thread also queries the sensors and writes results to a SQLite database at intervals.

Supported command line arguments are:

| Argument   | Default     | Description                                                 |
| ---------- | ----------- | ----------------------------------------------------------- |
| --db       | ./bme280.db | Path to the SQLite database                                 |
| --interval | 60          | Sampling interval in seconds                                |
| --bus      | 0           | I2C bus number (0 or 1 on a Raspberry Pi 1B)                |
| --addr     | 0x76        | I2C address (0x76 or 0x77)                                  |
| --host     | 0.0.0.0     | Bind address for the service. 0.0.0.0 exposes it on the LAN |
| --port     | 8080        | Port to listen on                                           |

The following endpoints are supported:

| Endpoint    | Description                               |
| ----------- | ----------------------------------------- |
| /api/health | Show the health of the service            |
| /api/latest | Show the current reading from the sensors |

## Example Output

To run the service, first update the configuration per the instructions under "Configuration Script", then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-bme-http.sh
```

Using a machine with access to the network to which the Pi is connected, or from the Pi itself, run the following commands to test the service, amending the port to the one on which the service is listening and replacing &lt;pi&gt; to the host name or IP address for the Pi on the local network.

### Health Check

```bash
curl http://<pi>:8080/health
```

Example output is:

```json
{"status":"ok","time":"2025-11-11T10:10:51Z"}
```

### Current Reading

```bash
curl http://<pi>:8080/api/now
```

Example output is:

```
{"time_utc":"2025-11-11T10:15:01Z","temperature_c":21.19,"pressure_hpa":999.11,"humidity_pct":52.1}
```

### Previous Reading

```bash
curl http://<pi>:8080/api/last
```

Example output is:

```
{"time_utc":"2025-11-11T10:15:01Z","temperature_c":21.19,"pressure_hpa":999.11,"humidity_pct":52.1}
```

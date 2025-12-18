## Overview

The Weather Service is a Python script that presents a simple web service that can be used to retrieve readings from the sensors in JSON format. A background thread also queries the sensors and writes results to a SQLite database at intervals.

Supported command line arguments are:

| Argument | Default      | Description                        |
| -------- | ------------ | ---------------------------------- |
| --db     | ./weather.db | Path to the SQLite database        |
| --no-lcd | -            | Suppress output to the LCD display |

The following endpoints are supported:

| Endpoint         | Description                                                         |
| ---------------- | ------------------------------------------------------------------- |
| /api/health      | Show the health of the service                                      |
| /api/bme/latest  | Show the latest BME280 readings captured by the background sampler  |
| /api/bme/off     | Stop collecting BME280 readings                                     |
| /api/bme/on      | Re-start collecting BME280 readings                                 |
| /api/veml/latest | Show the latest VEML770 readings captured by the background sampler |
| /api/veml/off    | Stop collecting VEML7700 readings                                   |
| /api/veml/on     | Re-start collecting VEML7700 readings                               |
| /api/sgp/latest  | Show the latest SGP40 readings captured by the background sampler   |
| /api/sgp/off     | Stop collecting SGP40 readings                                      |
| /api/sgp/on      | Re-start collecting SGP40 readings                                  |
| /api/lcd/off     | Stop displaying readings on the LCD display                         |
| /api/lcd/on      | Re-start displaying readings on the LCD display                     |

_Notes:_
1. The "off" and "on" endpoints only affect devices that were connected to the Pi when the weather station service was started. They don't support "hot-plugging" of devices after the service has started
2. When a sensor is turned back on, it won't report a reading until the next sampling interval
3. When the LCD is turned back on, it will only display a reading at the next display interval
4. If --no-lcd is specified when starting the service, the LCD's "on" endpoint can't be used to subsequently switch it on without restarting the service

## LCD Display

By default, readings are output to the LCD display at intervals (default 5s) in the following order:

- Temperature
- Pressure
- Humidity
- Illuminance
- Air quality

The --no-lcd argument can be used to suppress output to the LCD.

## Running Up The Service

To run the service, first update the configuration per the "Application Settings" section, then open a terminal window, cd to the working copy of the project and run the following command:

```bash
./scripts/run-weather-service.sh
```

Using a machine with access to the network to which the Pi is connected, or from the Pi itself, run the following commands to test the service, amending the port to the one on which the service is listening and replacing &lt;pi&gt; to the host name or IP address for the Pi on the local network.

## Data Retrieval Endpoints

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
curl http://<pi>:8080/api/bme/latest
```

Example output is:

```
{"time_utc":"2025-11-11T10:15:01Z","temperature_c":21.19,"pressure_hpa":999.11,"humidity_pct":52.1}
```

### Latest VEML7700 Sensor Readings

```bash
curl http://<pi>:8080/api/veml/latest
```

Example output is:

```
{"time_utc":"2025-11-16T09:20:50+00:00Z","gain":0.25,"integration_time_ms":100,"als":67,"white":181,"illuminance_lux":15.44}
```

### Latest SGP Sensor Readings

```bash
curl http://<pi>:8080/api/sgp/latest
```

Example output is:

```
{"time_utc":"2025-12-06T11:07:37+00:00Z","sraw":29825,"voc_index":0,"voc_label":"Excellent","voc_rating":"*****"}
```

## Device Control Endpoints

To use the device control (on/off) endpoints, use the PUT verb. For example, the following suspends collection of readings from the BME280:

```bash
curl -X PUT http://<pi>:8080/api/bme/off
```

It should confirm the operation with output similar to the following:

```
{"status":"ok","time":"2025-12-18T10:56:22+00:00Z"}
```
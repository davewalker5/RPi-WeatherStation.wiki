## Overview

<img src="https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/dashboard.png" width="600" alt="Dashboard"/>

The Dashboard application provides a simple automatically refreshing display of the sensor readings from the Weather Service running on the Raspberry Pi.

It's intended to be run:

1. As a daemon on the Pi
2. Interactively on the Pi
3. On another machine on the same network as the Pi

## Configuration

The configuration for the dashboard is in the file "src/dashboard/.env". It defines the following properties:

| Variable       | Default         | Description                                                          |
| -------------- | --------------- | -------------------------------------------------------------------- |
| FLASK_ENV      | development     | Run the Flask application in development mode                        |
| FLASK_DEBUG    | 1               | Run the Flask applciation with debugging enabled                     |
| WEATHER_HOST   | weatherpi.local | Hostname or IP address for the Pi as it appears on the local network |
| WEATHER_PORT   | 80              | Port on which the Weather Service is listening                       |
| WEATHER_SCHEME | http            | HTTP scheme to use to access to the Weather Service                  |
| TIMEOUT        | 2               | Request timeout in seconds                                           |
| DASHBOARD_PORT | 8096            | Port number on which the dashboard will be served                    |

These should be updated as required.

## Running the Dashboard

First, make sure the weather service is running on the Pi - either interactively or as a daemon.

Then run the following scripts from the Weather Station repository:

```bash
./scripts/make-venv.sh
./scripts/run-dashboard.sh
```

The output will look something like this:

```
* Serving Flask app 'dashboard.app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8096
 * Running on http://192.168.0.105:8096
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 131-376-688
```

To view the dashboard, open the URL indicated in the "running on" output, above, in a browser. You should see a page similar to the one in the screenshot, above. The page will refresh automatically every 60 seconds.

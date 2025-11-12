The BME Web Service can be run as a daemon using systemd. To configure the daemon:

- Create a folder that will be accessible to the service where the source and environment file can be stored
- A folder in /opt is recommended as this will be accessible and avoids permissions issues running the service
- Copy the "src" folder and the "weather.env" file to that folder
- Create a "data" folder within that folder
- Edit the "weather.env" file to set the environment appropriately for the BME280 breakout board and the location of the code
- Edit the WorkingDirectory and EnvironmentFile keys in the "weather.service" file to reflect the location of the service code
- Copy the "weather.service" file to the following folder:

```
/etc/systemd/system
```

- Run the following commands to load the service definition, start the service and check its status:

```bash
sudo systemctl daemon-reload
sudo systemctl restart weather.service
sudo systemctl status weather.service
```

- The output from the status command should be similar to the following:

```
weather.service - Weather logger + HTTP API (BME280)
     Loaded: loaded (/etc/systemd/system/weather.service; enabled; preset: enabled)
     Active: active (running) since Wed 2025-11-12 09:55:58 GMT; 4min 34s ago
   Main PID: 10438 (python3)
      Tasks: 2 (limit: 226)
        CPU: 3.683s
     CGroup: /system.slice/weather.service
             └─10438 /usr/bin/python3 -m main.bme-http --db /opt/weather/data/bme280.db --bus 0 --addr 0x76 --interval 60 --host 0.0.0.0 --port 80

Nov 12 09:55:58 pi1b systemd[1]: Started weather.service - Weather logger + HTTP API (BME280).
Nov 12 09:56:08 pi1b python3[10438]: BME280 is on bus 0 at address 0x76
Nov 12 09:56:08 pi1b python3[10438]: Database is at /opt/weather/data/bme280.db
Nov 12 09:56:08 pi1b python3[10438]: Serving on http://0.0.0.0:80
Nov 12 09:56:08 pi1b python3[10438]: Ctrl-C to stop
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u weather.service -n 20 -e
```

- The output should be similar to the following:

```
Nov 12 09:55:58 pi1b systemd[1]: Started weather.service - Weather logger + HTTP API (BME280).
Nov 12 09:56:08 pi1b python3[10438]: BME280 is on bus 0 at address 0x76
Nov 12 09:56:08 pi1b python3[10438]: Database is at /opt/weather/data/bme280.db
Nov 12 09:56:08 pi1b python3[10438]: Serving on http://0.0.0.0:80
Nov 12 09:56:08 pi1b python3[10438]: Ctrl-C to stop
```

- To stop the service and prevent it from running at startup, run the following commands:

```bash
sudo systemctl stop weather.service
sudo systemctl disable weather.service
```

- To restart it and allow it to run at startup, run the following commands:

```bash
sudo systemctl enable weather.service
sudo systemctl restart weather.service
```
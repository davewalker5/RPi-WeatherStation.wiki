The Weather Service can be run as a daemon using systemd. To configure the daemon:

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
weather.service - Raspberry Pi Weather Service
     Loaded: loaded (/etc/systemd/system/weather.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-11-13 08:23:50 GMT; 16s ago
   Main PID: 16084 (python3)
      Tasks: 2 (limit: 226)
        CPU: 3.337s
     CGroup: /system.slice/weather.service
             └─16084 /usr/bin/python3 -m main.weather-service --db /opt/weather/data/weather.db --retention 43200 --bus 0 --bme-addr 0x76 --interval 60 --host 0.0.0.0 --port 80

Nov 13 08:23:50 pi1b systemd[1]: Started weather.service - Raspberry Pi Weather Service.
Nov 13 08:24:04 pi1b python3[16084]: WEATHER-SERVICE.PY
Nov 13 08:24:04 pi1b python3[16084]: port : 80
Nov 13 08:24:04 pi1b python3[16084]: host : 0.0.0.0
Nov 13 08:24:04 pi1b python3[16084]: bus : 0
Nov 13 08:24:04 pi1b python3[16084]: bme_addr : 0x76
Nov 13 08:24:04 pi1b python3[16084]: db : /opt/weather/data/weather.db
Nov 13 08:24:04 pi1b python3[16084]: interval : 60.0
Nov 13 08:24:04 pi1b python3[16084]: retention : 43200
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u weather.service -n 20 -e
```

- The output should be similar to the following:

```
Nov 13 08:23:50 pi1b systemd[1]: Started weather.service - Raspberry Pi Weather Service.
Nov 13 08:24:04 pi1b python3[16084]: WEATHER-SERVICE.PY
Nov 13 08:24:04 pi1b python3[16084]: port : 80
Nov 13 08:24:04 pi1b python3[16084]: host : 0.0.0.0
Nov 13 08:24:04 pi1b python3[16084]: bus : 0
Nov 13 08:24:04 pi1b python3[16084]: bme_addr : 0x76
Nov 13 08:24:04 pi1b python3[16084]: db : /opt/weather/data/weather.db
Nov 13 08:24:04 pi1b python3[16084]: interval : 60.0
Nov 13 08:24:04 pi1b python3[16084]: retention : 43200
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
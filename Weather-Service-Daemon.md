The Weather Service can be run as a daemon using systemd. To configure the daemon:

- Create a folder that will be accessible to the service where the source and environment file can be stored
- A folder in /opt is recommended as this will be accessible and avoids permissions issues running the service
- Copy the "src" folder and the "weather.env" file to that folder
- Create a "data" folder within that folder
- Edit the "weather.env" file to set the environment appropriately for the sensors and the location of the code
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
● weather.service - Raspberry Pi Weather Service
     Loaded: loaded (/etc/systemd/system/weather.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2025-12-16 21:42:58 GMT; 394ms ago
   Main PID: 16842 (python3)
      Tasks: 1 (limit: 876)
        CPU: 142ms
     CGroup: /system.slice/weather.service
             └─16842 /usr/bin/python3 -m main.weather-service --db /opt/weather/data/weather.db

Dec 16 21:42:58 weatherpi systemd[1]: Started Raspberry Pi Weather Service.
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u weather.service -n 20 -e
```

- The output should be similar to the following:

```
Dec 16 21:42:58 weatherpi systemd[1]: Started Raspberry Pi Weather Service.
Dec 16 21:43:01 weatherpi python3[16842]: WEATHER-SERVICE.PY
Dec 16 21:43:01 weatherpi python3[16842]: db : /opt/weather/data/weather.db
Dec 16 21:43:01 weatherpi python3[16842]: no_lcd : False
Dec 16 21:43:01 weatherpi python3[16842]: Starting the server on http://0.0.0.0:80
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
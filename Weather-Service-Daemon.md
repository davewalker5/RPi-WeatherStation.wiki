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
     Loaded: loaded (/etc/systemd/system/weather.service; disabled; vendor preset: enabled)
     Active: active (running) since Sat 2025-12-06 11:13:49 GMT; 7s ago
   Main PID: 6884 (python3)
      Tasks: 3 (limit: 876)
        CPU: 2.366s
     CGroup: /system.slice/weather.service
             └─6884 /usr/bin/python3 -m main.weather-service --db /opt/weather/data/weather.db --retention 43200 --bus 1 --bme-addr 0x76 --veml-addr 0x10 --veml-gain 0.25 --veml-i>

Dec 06 11:13:51 weatherpi python3[6884]: veml_addr : 0x10
Dec 06 11:13:51 weatherpi python3[6884]: veml_gain : 0.25
Dec 06 11:13:51 weatherpi python3[6884]: veml_integration_ms : 100
Dec 06 11:13:51 weatherpi python3[6884]: sgp_addr : 0x59
Dec 06 11:13:51 weatherpi python3[6884]: lcd_addr : 0x27
Dec 06 11:13:51 weatherpi python3[6884]: db : /opt/weather/data/weather.db
Dec 06 11:13:51 weatherpi python3[6884]: sample_interval : 60.0
Dec 06 11:13:51 weatherpi python3[6884]: display_interval : 5.0
Dec 06 11:13:51 weatherpi python3[6884]: no_lcd : False
Dec 06 11:13:51 weatherpi python3[6884]: retention : 43200
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u weather.service -n 20 -e
```

- The output should be similar to the following:

```
Dec 06 11:13:49 weatherpi systemd[1]: Started Raspberry Pi Weather Service.
Dec 06 11:13:51 weatherpi python3[6884]: WEATHER-SERVICE.PY
Dec 06 11:13:51 weatherpi python3[6884]: port : 80
Dec 06 11:13:51 weatherpi python3[6884]: host : 0.0.0.0
Dec 06 11:13:51 weatherpi python3[6884]: bus : 1
Dec 06 11:13:51 weatherpi python3[6884]: bme_addr : 0x76
Dec 06 11:13:51 weatherpi python3[6884]: veml_addr : 0x10
Dec 06 11:13:51 weatherpi python3[6884]: veml_gain : 0.25
Dec 06 11:13:51 weatherpi python3[6884]: veml_integration_ms : 100
Dec 06 11:13:51 weatherpi python3[6884]: sgp_addr : 0x59
Dec 06 11:13:51 weatherpi python3[6884]: lcd_addr : 0x27
Dec 06 11:13:51 weatherpi python3[6884]: db : /opt/weather/data/weather.db
Dec 06 11:13:51 weatherpi python3[6884]: sample_interval : 60.0
Dec 06 11:13:51 weatherpi python3[6884]: display_interval : 5.0
Dec 06 11:13:51 weatherpi python3[6884]: no_lcd : False
Dec 06 11:13:51 weatherpi python3[6884]: retention : 43200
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
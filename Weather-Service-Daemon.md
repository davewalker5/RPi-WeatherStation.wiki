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
     Active: active (running) since Tue 2025-12-16 07:41:04 GMT; 31s ago
   Main PID: 5878 (python3)
      Tasks: 2 (limit: 876)
        CPU: 2.760s
     CGroup: /system.slice/weather.service
             └─5878 /usr/bin/python3 -m main.weather-service --db /opt/weather/data/weather.db --retention 0 --bus 1 --bme-addr 0x76 --veml-addr 0x10 --veml-gain 0.25 --veml-integ>

Dec 16 07:41:06 weatherpi python3[5878]: veml_integration_ms : 100
Dec 16 07:41:06 weatherpi python3[5878]: sgp_addr : 0x59
Dec 16 07:41:06 weatherpi python3[5878]: sgp_channel : 7
Dec 16 07:41:06 weatherpi python3[5878]: lcd_addr : 0x27
Dec 16 07:41:06 weatherpi python3[5878]: lcd_channel : 4
Dec 16 07:41:06 weatherpi python3[5878]: db : /opt/weather/data/weather.db
Dec 16 07:41:06 weatherpi python3[5878]: sample_interval : 60
Dec 16 07:41:06 weatherpi python3[5878]: display_interval : 5
Dec 16 07:41:06 weatherpi python3[5878]: no_lcd : False
Dec 16 07:41:06 weatherpi python3[5878]: retention : 0
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u weather.service -n 20 -e
```

- The output should be similar to the following:

```
Dec 16 07:41:06 weatherpi python3[5878]: WEATHER-SERVICE.PY
Dec 16 07:41:06 weatherpi python3[5878]: port : 80
Dec 16 07:41:06 weatherpi python3[5878]: host : 0.0.0.0
Dec 16 07:41:06 weatherpi python3[5878]: bus : 1
Dec 16 07:41:06 weatherpi python3[5878]: mux_addr : 0x70
Dec 16 07:41:06 weatherpi python3[5878]: bme_addr : 0x76
Dec 16 07:41:06 weatherpi python3[5878]: bme_channel : 5
Dec 16 07:41:06 weatherpi python3[5878]: veml_addr : 0x10
Dec 16 07:41:06 weatherpi python3[5878]: veml_channel : 6
Dec 16 07:41:06 weatherpi python3[5878]: veml_gain : 0.25
Dec 16 07:41:06 weatherpi python3[5878]: veml_integration_ms : 100
Dec 16 07:41:06 weatherpi python3[5878]: sgp_addr : 0x59
Dec 16 07:41:06 weatherpi python3[5878]: sgp_channel : 7
Dec 16 07:41:06 weatherpi python3[5878]: lcd_addr : 0x27
Dec 16 07:41:06 weatherpi python3[5878]: lcd_channel : 4
Dec 16 07:41:06 weatherpi python3[5878]: db : /opt/weather/data/weather.db
Dec 16 07:41:06 weatherpi python3[5878]: sample_interval : 60
Dec 16 07:41:06 weatherpi python3[5878]: display_interval : 5
Dec 16 07:41:06 weatherpi python3[5878]: no_lcd : False
Dec 16 07:41:06 weatherpi python3[5878]: retention : 0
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
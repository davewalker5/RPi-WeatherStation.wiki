The Dashboard can be run as a daemon using systemd. To configure the daemon:

- Create a folder that will be accessible to the service where the source can be stored
- A folder in /opt is recommended as this will be accessible and avoids permissions issues running the service
- Copy the following to that folder:
  - src
  - scripts
  - requirements.txt
- Edit the "src/dashboard/dashboard.env" file and set the environment appropriately then copy it into the "src/dashboard" folder
- Edit the "dashboard.service" file and change the paths to reflect the location of the dashboard
- Create a virtual environment by changing to the folder containing the code and running the following command:

```bash
./scripts/make-venv.sh
```

- You may need to use "sudo" to elevate privileges when making the environment
- Copy the "dashboard.service" file to the following folder:

```
/etc/systemd/system
```

- Make sure the weather service is running on the Pi
- Then run the following commands to load the service definition, start the service and check its status:

```bash
sudo systemctl daemon-reload
sudo systemctl restart dashboard.service
sudo systemctl status dashboard.service
```

- The output from the status command should be similar to the following:

```
● dashboard.service - Raspberry Pi Weather Dashboard
     Loaded: loaded (/etc/systemd/system/dashboard.service; disabled; vendor preset: enabled)
     Active: active (running) since Mon 2025-12-08 13:19:51 GMT; 5s ago
   Main PID: 12811 (gunicorn)
      Tasks: 2 (limit: 876)
        CPU: 4.842s
     CGroup: /system.slice/dashboard.service
             ├─12811 /opt/weather/venv/bin/python /opt/weather/venv/bin/gunicorn -b 0.0.0.0:8096 app:app
             └─12812 /opt/weather/venv/bin/python /opt/weather/venv/bin/gunicorn -b 0.0.0.0:8096 app:app

Dec 08 13:19:51 weatherpi systemd[1]: Started Raspberry Pi Weather Dashboard.
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Starting gunicorn 23.0.0
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Listening at: http://0.0.0.0:8096 (12811)
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Using worker: sync
Dec 08 13:19:53 weatherpi gunicorn[12812]: [2025-12-08 13:19:53 +0000] [12812] [INFO] Booting worker with pid: 12812
```

- The service logs to the systemd journal
- To view the service logs run the following:

```bash
journalctl -u dashboard.service -n 20 -e
```

- The output should be similar to the following:

```
Dec 08 13:19:51 weatherpi systemd[1]: Started Raspberry Pi Weather Dashboard.
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Starting gunicorn 23.0.0
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Listening at: http://0.0.0.0:8096 (12811)
Dec 08 13:19:53 weatherpi gunicorn[12811]: [2025-12-08 13:19:53 +0000] [12811] [INFO] Using worker: sync
Dec 08 13:19:53 weatherpi gunicorn[12812]: [2025-12-08 13:19:53 +0000] [12812] [INFO] Booting worker with pid: 12812
```

- To stop the service and prevent it from running at startup, run the following commands:

```bash
sudo systemctl stop dashboard.service
sudo systemctl disable dashboard.service
```

- To restart it and allow it to run at startup, run the following commands:

```bash
sudo systemctl enable dashboard.service
sudo systemctl restart dashboard.service
```
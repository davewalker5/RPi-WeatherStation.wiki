<img src="https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/dashboard.png" width="600" alt="Raspberry Pi Weather Station"/>


The RPi-WeatherStation is a simple home weather station based around a [Waveshare Raspberry Pi Zero WH](https://www.waveshare.com/wiki/Raspberry_Pi_Zero).

It provides command-line logging scripts for periodic capture of sensor readings and storage of those readings in a SQLite database along with a simple dashboard to present the latest readings in a web browser.

It also implements a simple web service that can be run either as a command-lin script or installed as a systemd daemon. The web service periodically scans all the sensors, stores the data in a SQLite database and exposes endpoints to query the latest readings.

The following is a table of the current supported sensors:

| Measurement | Sensor | Reference |
| --- | --- | --- |
| Temperature | BME280 | [Bosch BME280 datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) |
| Pressure |  BME280 | [Bosch BME280 datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) |
| Humidity |  BME280 | [Bosch BME280 datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) |
| Illuminance | VEML7700 | [VEML7700 datasheet](https://www.vishay.com/docs/84286/veml7700.pdf) |
| Air Quality | SGP40 | [Sensiron SGP40 datasheet](https://sensirion.com/resource/datasheet/sgp40?utm_source=chatgpt.com) |

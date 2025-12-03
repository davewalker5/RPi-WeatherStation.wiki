## Package Installation

To use I2C devices and enable data persistence using SQLite, the following packages should be installed:

```bash
sudo apt install i2c-tools
sudo apt install sqlite3
```

Ensure I2C is enabled in config:

```bash
sudo raspi-config
```

Then enable I2C in "Interfacing Options" and reboot the Pi.

## python-smbus2

For the Waveshare Raspberry Pi Zero WH running Bullseye, I had to download the python-smbus2 package from the following URL:

```
https://packages.debian.org/trixie/armhf/python3-smbus2/download
```

Then install it manually using:

```bash
sudo dpkg -i python3-smbus2_0.4.3-1_armhf.deb
```

## Installation Checks

Check that I2C kernel modules are loaded:

```bash
lsmod | grep i2c
```

This should produce the following output

```
i2c_bcm2835             7931  0
i2c_dev                 6915  0 
```

Next, check that the I2C device file exists

```bash
ls -l /dev/i2c-*
```

You should see:

```
crw-rw---- 1 root i2c 89, 1 Dec  3 16:05 /dev/i2c-<n>
```

Where _&lt;n&gt;_ is either 0 or 1.
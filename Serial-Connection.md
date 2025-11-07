## Overview

The Raspberry Pi 1B lacks WiFi capability so in the absence of a USB WiFi dongle a USB-to-TTL UART connector is a suitable alternative. The connector used in this project is:

> WINGONEER<sup>®</sup> CP2104 Serial Converter USB 2.0 To TTL UART 6PIN Module

To use the converter, complete the host and Raspberry Pi installation and configuraiton actions, listed below, wire the connector to the Pi's GPIO header and connect to the Pi boots.

The following example assumes the above converter, that minicom is used to connect and that the Silicon Labs drivers have been installed on the host:

```bash
minicom -D /dev/tty.SLAB_USBtoUART -b 115200
```

As the Pi boots, you should see the boot messages being logged. On completion of boot, you should be prompted to log in.

## Installation

### Host Computer

To use the above connector, the CP210x USB to UART driver should be downloaded and installed from the Silicon Labs website:

[P210x USB to UART Bridge VCP Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=overview)

### macOS Tahoe 26

The current project used an Apple Silicon host running Taho 26. The installation looked, at first, as though it had hung and failed, but after a reboot on inspection the necessary system extension had been installed. After installationrun the following command:

```bash
ls /dev/tty.* | grep SLAB
```

It should produce something like the following output:

```
/dev/tty.SLAB_USBtoUART
```

The "screen" application that's distributed as part of macOS can be used to connect to the Pi over the serial connection or, alternatively, minicom can be installed along with lrzsz for file transfers. These can be installed using [Homebrew](https://brew.sh):

```
brew install mninicom
brew install lrzsz
```

### Raspberry Pi

Shut down the Pi and mount the SD card on the host computer. For recent versions of Raspberry Pi OS it's likely to mount as "bootfs" so, for example, on macOS it mounts as:

```
/Volumes/bootfs
```

Examine the config.txt file in bootfs/firmware and make sure it contains the following:

```
enable_uart=1
```

Examine the cmdline.txt file in bootfs/firmware and make sure it contains something similar to the following:

```
console=serial0,115200 console=tty1 root=PARTUUID=3eb82dab-02 rootfstype=ext4 fsck.repair=yes rootwait quiet splash
```

"serial0,115200" is required and it's essential the line does _not_ contain the following:

```
plymouth.ignore-serial-consoles
```

To support file transfer, the following should be installed on the Pi:

```bash
sudo apt update
sudo apt install lrzsz
```

However, with no WiFi connection the .deb file needs to be downloaded from a suitable source and transferred manually via the Pi's SD card. See the section on "Offline Package Installation" for details.

### Wiring

The following connections should be made between the serial converter and the GPIO header on the Rasberry Pi:

| Serial Converter | GPIO Pin Number | GPIO Pin Description          |
| ---------------- | --------------- | ----------------------------- |
| GND              | 6               | Ground                        |
| RXD              | 8               | GPIO14 UART0_TXD <sup>1</sup> |
| TXD              | 10              | GPIO14 UART0_RXD <sup>1</sup> |

__Notes:__
1. Note the RXD/TXD crossover
2. The above is correct for an 2011 Raspberry Pi but should be checked against the pin-out for the model being used

The following images illustrate this wiring, with black, orange and white jumpers being used for the serial converter GND, RXD and TXD pins, respectively:

![Serial Converter Wiring](https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/serial-connector-wiring.jpg)

![GPIO Wiring](https://github.com/davewalker5/RPi-WeatherStation/blob/main/diagrams/serial-to-gpio-wiring.jpg)

## File Transfer

To transfer a file over the serial connection using minicom:

1. Connect to the Pi, as illustrated above
2. On the Pi, enter "rz" to receive a file
3. Use ESC+Z to open the minicom menu
4. Select S from the menu
5. Select ZMODEM as the transfer protocol
6. In the file selection menu, select the files to transfer and hit ENTER to transfer them

On completion of transfer, control will return to the prompt on the Pi.

> [!NOTE]  
> Minicom captures many CTRL key combinations, including CTRL-Z. On macOS, the alternative CTRL-A may not work in which case ESC-Z provides an alternative. You may need to experiment with your own setup to see which key combination works
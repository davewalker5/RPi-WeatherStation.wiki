## Architecture

The following summarises the architecture for various models of Raspberry Pi:

| Version                        | Model                      | Architecture | 32-bit | 64-bit |
| ------------------------------ | -------------------------- | ------------ | ------ | ------ |
| Raspberry Pi 1                 | A, B, A+, B+, Zero, Zero W | ARMv6        | Yes    | No     |
| Raspberry Pi 2                 | -                          | ARMv7        | Yes    | No     |
| Raspberry Pi 3, 4, 5, Zero 2 W | -                          | ARMv8        | Yes    | Yes    |

The 1B used in this project is ARMv6 and the latest debian packages don't run cleanly on it, often giving "illegal instruction" errors, as they assume ARMv7 and later.

## Download

The following is a reliable source for ARMv6 .deb files that can be downloaded and copied to the Pi via the SD card:

http://raspbian.raspberrypi.org/raspbian/

## Installation on the Raspberry Pi

- Mount the Pi SD card on the host computer
- For recent versions of Raspberry Pi OS it's likely to mount as "bootfs" so, for example, on macOS it'll be mounted at "/Volumes/bootfs" 
- Create a folder "transfer" in "bootfs"
- Copy the downloaded .deb files to that folder
- Dismount the SD card, put it back in the Pi and reboot
- The bootfs partition is mounted as /boot/firmware, so the transfer folder will be at:

```
/boot/firmware/transfer
```

- Change to this folder
- For each package file:

```bash
sudo dpkg -i <package>.deb
```

- Where _&lt;package&gt;_ is the package name
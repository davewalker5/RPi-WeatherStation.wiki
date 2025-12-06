## OS Download

If necessary, old versions of the Raspberry Pi operating system can be downloaded from the following site:

[https://downloads.raspberrypi.org/raspios_oldstable_armhf/images/](https://downloads.raspberrypi.org/raspios_oldstable_armhf/images/)

## Erasing the SD Card

> [!WARNING]  
> Make certain you identify the correct device when running the following commands as the changes are destructive and not reversible

- The instructions in this section are for an Apple MacBook
- Mount the SD card and identify it using the following command:

```bash
diskutil list
```

- The entry of interest will look something like this, where "external, physical" is important:

```
/dev/disk4 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *31.9 GB    disk4
   1:             Windows_FAT_32 bootfs                  536.9 MB   disk4s1
   2:                      Linux                         31.4 GB    disk4s2
```

- Enter the following commands to wipe the card before imaging, making sure to replace "/dev/disk4" with the appropriate device on your system:

```bash
diskutil unmountDisk /dev/disk4
sudo diskutil eraseDisk FAT32 PI /dev/disk4
```

- Remove and remount the card ready for imaging

## Installing the OS on the SD Card

- Use the Raspberry Pi Imager to create an SD card from the following distribution:

```
2025-05-06-raspios-bullseye-armhf.img.xz
```

- It can be downloaded from the site listed above

## Download the Broadcom Firmware

- http://archive.raspberrypi.org/debian/pool/main/f/firmware-nonfree/firmware-brcm80211_20230210-5~bpo11+1+rpt2_all.deb
- http://archive.raspberrypi.org/debian/pool/main/r/raspberrypi-firmware/raspberrypi-kernel_1.20230405-1_armhf.deb
- http://archive.raspberrypi.org/debian/pool/main/r/raspberrypi-firmware/raspberrypi-bootloader_1.20230405-1_armhf.deb

## Pre-First Boot Actions

> [!NOTE]  
> For first boot, WiFi and Bluetooth are disabled to avoid issues booting the Pi so a serial connection to the Pi is required. Before proceding, the instructions regarding "config.txt" and "cmdline.txt" in the Serial Connections section should be completed

- Mount the SD card on the host computer and edit the file /bootfs/config.txt
- Add the following:

```
dtoverlay=disable-wifi
```

- Create a hashed password for the user that will be created - the following is the openssl command to do this but any suitable generator may be used:

```bash
openssl passwd -6
```

- This prompts for the password, prompts again to confirm then displays the hashed password text
- Create the file /bootfs/userconf.txt and add the following:

```
username:hashed-password
```

- Where _username_ is the name of the user and _hashed-password_ is the hashed password text
- Create a "broadcom" folder in /bootfs and copy the Broadcom firmware files into it
- Put the SD card into the Pi and boot it
- Once boot completes, you should be able to log in using the credentials specified in userconf.txt

## Install the Broadcom Firmware

- On the Pi, enter the following commands to install the downloaded broadcom software

```bash
cd /boot/broadcom
sudo dpkg -i raspberrypi-kernel_1.20230405-1_armhf.deb
sudo dpkg -i raspberrypi-bootloader_1.20230405-1_armhf.deb
sudo dpkg -i firmware-brcm80211_20230210-5~bpo11+1+rpt2_all.deb
```

- Edit the /boot/config.txt file and comment out the line disabling WiFi
- Reboot the Pi

## Completion Actions

- Use raspi-config to:
  - Set the hostname
  - Join a WiFi network
  - Enable SSH
  - Enable the SPI interface
  - Enable the I2C interface
- Once done, the Pi will likely reboot but if not reboot manually

## Enable File Sharing

- Install Samba using the following commands:

```bash
sudo apt update
sudo apt install samba samba-common-bin
```

- Set the permissions for each folder to be shared:

```bash
chmod 775 /path/to/folder
```

- Edit the Samba configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

- For each folder to be shared, add a section based on the following to the bottom of the configuration file:

```
[ShareName]
   path = /path/to/folder
   browseable = yes
   writeable = yes
   create mask = 0775
   directory mask = 0775
   public = no
```

- Replace _ShareName_ with the share name that will be seen by machines connecting to the share
- Set a password for the username that will be used to connect to the share:

```bash
sudo smbpasswd -a <user-name>
```

- Restart Samba:

```bash
sudo systemctl restart smbd
```

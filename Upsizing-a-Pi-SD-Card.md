## Process Overview

- Mount the SD card on a machine with sufficient disk space to hold an image of it (in this case, an Apple macBook)
- Make a block-level image of the card
- Mount the new SD card on the same machine
- Write the block level image to it
- Boot the Pi from the new SD card
- Expand the filesystem so the Pi can use all the extra space

## Instructions

### Creating the Disk Image

Mount the SD card on the machine that will make the image and identify the disk using the following:

```bash
diskutil list
```

Locate the entry for the SD card. It should look something like this:

```
/dev/disk4 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *15.9 GB    disk4
   1:             Windows_FAT_32 bootfs                  536.9 MB   disk4s1
   2:                      Linux                         15.4 GB    disk4s2
```

The remainder of this example will assume "/dev/disk4" - substitute whichever device matches the Pi SD card.

Make an image of the disk:

```bash
sudo diskutil unmountDisk /dev/disk4
sudo dd if=/dev/rdisk4 of=pi.img bs=4m conv=sync
```

Note that "/dev/rdisk4", the raw device, is used as this makes the copy faster.

### Copying the Image to a New Card

Unmount the original SD card, mount the new one and, again, use diskutil to confirm the disk number. Then copy the image to it:

```bash
sudo diskutil unmountDisk /dev/disk4
sudo dd if=pi.img of=/dev/rdisk4 bs=4m conv=sync
```

Once the copy is complete, eject it cleanly:

```bash
diskutil eject /dev/disk4
```

### Expand the Filesystem

Boot the Pi using the new card then run the configuration tool:

```bash
sudo raspi-config
```

Under “Advanced Options”, select “Expand Filesystem” and, once complete, reboot the Pi.

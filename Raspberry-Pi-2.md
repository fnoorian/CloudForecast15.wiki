## Installing Ubuntu MATE from Windows

1. Get Ubuntu image for Raspberry Pi from https://ubuntu-mate.org/raspberry-pi/.
2. Extract the image file from downloaded bz2 archive.
3. Get Win32 Disk Imager http://sourceforge.net/projects/win32diskimager/.
4. Write the image file to SD card using Win32 Disk Imager.
5. Boot up Ubuntu from the SD card! Follow on screen instructions to complete Ubuntu installation

## Increase size of the Ubuntu partition on SD card
The image only allocates 4 GB of space to the root partition, the rest of the free space being unallocated.
Use gparted on another machine to resize it on the SD Card.

## Using SSH
Openssh server is installed with the image files.

To use Putty, go to "Connection → SSH → Kex". There, select "Diffie-Hellman group exchange" and move it to the bottom of the list, so it is not used. Then use Putty as normal. [Reference](https://blog.nytsoi.net/2015/07/13/putty-kex-error)

## Reinstalling NOOBS and Raspbian

See https://www.raspberrypi.org/documentation/installation/noobs.md.
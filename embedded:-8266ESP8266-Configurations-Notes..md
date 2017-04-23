The build is actually really simple, it doesn't even create objects just compiles everything in one shot calling xtensa's gcc on the source and libraries all at once.

The make file has a set of tools for building and flashing the system.

```
Usage: make [command] [VARIABLES]

all....... Build the binaries
debug..... Build a .map and .lst file.  Useful for seeing what's going on
           behind the scenes.
burn ..... Write firmware to chip using a regular serial port
burnweb .. Write data for the Web-GUI to chip using a regular serial
           port
netburn .. Same as 'burn' but transfer firmware over the network rather
           than the serial port (if supported by the existing firmware
           on the chip)
netweb ... Same as 'burnweb' but transfer data over network if supported
           by firmware currently on the chip
getips ... Get a list with IPs of esp82xxs connected to your network
usbburn .. Burn via PRE-RELEASE USB loader (will probably change)
usbweb ... Burn webpage by PRE-RELEASE USB loader (will probably change)


More commands: all, clean, purge, dumprom
```

* make includes user.cfg which is where you can configure many things.  I'm making note of the things I needed to change as an example:

```
PORT  = /dev/ttyUSB4    # could also be /dev/ttyACM0
FWBURNFLAGS  = -b 460800
```

* make burn
will put the newly created image into your ESP flash.

* make burnweb
will put the web content on to the flash as well.

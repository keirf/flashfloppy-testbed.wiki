
To run TestBed, connect a regular Gotek installed with FlashFloppy
(the *Device-Under-Test* or *DUT*) to the testbed Gotek via a straight
ribbon cable. Prepare a blank formatted USB stick by running `make
images` and then mount the stick and copy the contents of the
**images/** folder to the *root* of the USB stick.

Insert the USB stick into the Gotek DUT, then flash and start the TestBed
Gotek:
```
 # make flash start serial
```

Note that the correct serial device needs to be specified in the Makefile
(default is */dev/ttyUSB1*; yours could be */dev/ttyUSB0* for example)

![TestBed in operation](assets/operation.jpg)

Pressing any key at the serial terminal will crash the testbed
to abruptly end the test session.

To restart tests without reflashing the firmware:
```
 # make start serial
```

And you may additionally log to a file in the usual way:
```
 # make start serial | tee log.txt
```

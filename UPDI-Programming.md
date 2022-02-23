## Overview

* [Info in Spence Konde core](https://github.com/SpenceKonde/megaTinyCore#updi-programming)
* program using USB-serial cable and [pymcuprog](https://pypi.org/project/pymcuprog/)

## Wiring Connection
```
                        Vcc                     Vcc
                        +-+                     +-+
                         |                       |
 +---------------------+ |                       | +--------------------+
 | Serial port         +-+                       +-+  AVR device        |
 |                     |      +----------+         |                    |
 |                  TX +------+   1k     +---------+ UPDI               |
 |                     |      +----------+    |    |                    |
 |                     |                      |    |                    |
 |                  RX +----------------------+    |                    |
 |                     |                           |                    |
 |                     +--+                     +--+                    |
 +---------------------+  |                     |  +--------------------+
                         +-+                   +-+
                         GND                   GND
```

## Basic Test

Read fuses:
```
pymcuprog -d attiny817 -t uart -u /dev/ttyUSB0 -m fuses read
```

Example output:
```
$ pymcuprog -d attiny817 -t uart -u /dev/ttyUSB0 -m fuses read
Pinging device...
Ping response: 1E9320
Reading...
Memory type: fuses
------------
0x001280: 00 

0x001281: 00 

0x001282: 02 

0x001283: FF 

0x001284: 00 

0x001285: C5 

0x001286: 04 

0x001287: 00 

0x001288: 00 

0x001289: FF 
------------


Done.
```

## Quick Ref

### Program
```
pymcuprog -d attiny817 -t uart -u /dev/ttyUSB0 -f firmware.hex write
```
### Erase
```
pymcuprog -d attiny817 -t uart -u /dev/ttyUSB0 -m flash erase
```
```
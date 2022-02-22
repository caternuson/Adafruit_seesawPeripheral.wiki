## Overview

* [Arduino Wire Lib Ref](https://www.arduino.cc/en/reference/wire)
* `begin(ADDR)` -> create I2C device with address `ADDR`
  * `onReceive(handler)` device receives a transmission from host, ex: `I2C.writeto()`
    * bytes are buffered and handler is called after I2C stop
    * number of bytes sent is passed to handler, ex :`receiveEvent(int howMany)`
    * can also loop on `Wire.available()` in handler
  * `onRequest(handler)` host requests data from slave device, ex: `I2C.readfrom()`

## megaTinyCore Implementation

* [source](https://github.com/SpenceKonde/megaTinyCore/tree/master/megaavr/libraries/Wire/src)
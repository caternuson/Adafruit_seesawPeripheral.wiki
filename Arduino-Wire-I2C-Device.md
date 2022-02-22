## Overview

* [Arduino Wire Lib Ref](https://www.arduino.cc/en/reference/wire)
* `begin(ADDR)` -> create I2C device with address `ADDR`
  * `onReceive(handler)` device receives a transmission from host, ex: `I2C.writeto()`
    * bytes are buffered and handler is called after I2C stop
    * number of bytes sent is passed to handler, ex :`receiveEvent(int howMany)`
    * can also loop on `Wire.available()` in handler
  * `onRequest(handler)` host requests data from slave device, ex: `I2C.readfrom()`

## ATtiny817 TWI Peripheral

* **not** a general purpose sercom (like SAMD)
* single interrupt `TWI0_TWIS` = `TWI Client Interrupt`
  * `DIF` data interrupt
  * `APIF` address match OR stop


## megaTinyCore Implementation

* [source](https://github.com/SpenceKonde/megaTinyCore/tree/master/megaavr/libraries/Wire/src)
* `begin(ADDR)` calls [TWI_SlaveInit](https://github.com/SpenceKonde/megaTinyCore/blob/af404b28fac41f37f252992b5fbec781c6e306fb/megaavr/libraries/Wire/src/twi.c#L100)
  * lots of config passed using `vars` struct ([def](https://github.com/SpenceKonde/megaTinyCore/blob/af404b28fac41f37f252992b5fbec781c6e306fb/megaavr/libraries/Wire/src/twi.h#L184))
  * `vars.user_onReceive`
  * `vars.user_onRequest`
* TWI peripheral IRQ `TWI0_TWIS` mapped using macro [here](https://github.com/SpenceKonde/megaTinyCore/blob/af404b28fac41f37f252992b5fbec781c6e306fb/megaavr/libraries/Wire/src/Wire.cpp#L776)
  * `TWI0_TWIS` -> `TwoWire::onSlaveIRQ`
* `onSlaveIRQ` ([ref](https://github.com/SpenceKonde/megaTinyCore/blob/af404b28fac41f37f252992b5fbec781c6e306fb/megaavr/libraries/Wire/src/Wire.cpp#L698)) just calls `TWI_HandleSlaveIRQ`
* `TWI_HandleSlaveIRQ` ([ref](https://github.com/SpenceKonde/megaTinyCore/blob/af404b28fac41f37f252992b5fbec781c6e306fb/megaavr/libraries/Wire/src/twi.c#L496)) has actual handling code logic

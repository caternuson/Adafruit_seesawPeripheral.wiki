## ATtiny817 Hardware 

The CPU has a single vector table entry:

| Vector<br/>Number | Program<br/>Address | Peripheral<br/>Source | Description |
|-------------------|---------------------|-----------------------|-------------|
| 19 | 0x13 | `TWI0_TWIS` | Two-Wire Interface/I 2 C Client interrupt |

Triggers on any TWI peripheral interrupt source:

* `TWI0.SSTATUS.DIF` Data Interrupt Flag
  * Use `TWI0.SSTATUS.DIR` to determine if host read (1) or host write (0)
* `TWI0.SSTATUS.APIF` Address Match or Stop
  * Use `TWI0.SSTATUS.AP` to determine address (1) or stop (0)

## Software Tie In

Vector table tie in done in [Wire.cpp](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/Wire.cpp#L776):
```cpp
ISR(TWI0_TWIS_vect) {
  TwoWire::onSlaveIRQ(&TWI0);
}
```
which is [defined](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/Wire.cpp#L698) in same file. For case of a single TWI peripheral `TwoWire::onSlaveIRQ` directly calls `TWI_HandleSlaveIRQ`, effectively:
```cpp
void TwoWire::onSlaveIRQ(TWI_t *module) {
  TWI_HandleSlaveIRQ(&(Wire.vars));
}
```
which is defined in [twi.c](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/twi.c#L496). This contains the main logic for determining what is happening and calling other helper funcs as appropriate. The helper funcs are:
  * `SlaveIRQ_AddrRead` calls `NotifyUser_onReceive()` and `NotifyUser_onRequest()`
  * `SlaveIRQ_AddrWrite`
  * `SlaveIRQ_Stop` calls `NotifyUser_onReceive()`
  * `SlaveIRQ_DataReadNack` 
  * `SlaveIRQ_DataReadAck` puts data from `SDATA` register into `txBuffer`
  * `SlaveIRQ_DataWrite` puts data into `rxBuffer`

User sketch uses `Wire.onReceive()` [[ref](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/Wire.cpp#L727)] and `Wire.onRequest()` [[ref](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/Wire.cpp#L751)] to register callbacks. These get stored in the `vars` member variable of `TwoWire`, which is a of type `twiData` [[ref](https://github.com/SpenceKonde/megaTinyCore/blob/ab98b6afcb1e830e9e5536592f49f32eec114892/megaavr/libraries/Wire/src/twi.h#L184)].
  * `vars.user_onReceive =` whatever function is passed in by `Wire.onRecieve()`
  * `vars.user_onRequest =` whatever function is passed in by `Wire.onRequest()`

## CPU Interrupt Controller

* See CH.13 of datasheet


## Interrupt Vector Map

From Table 7-2 in Datasheet.

| Number | Address | Peripheral | Description |
|--------|---------|------------|-------------|
| 0 | 0x00 | RESET | |
| 1 | 0x01 | CRCSCAN_NMI | Non-Maskable Interrupt available for CRCSCAN |
| 2 | 0x02 | BOD_VLM | Voltage Level Monitor interrupt |
| 3 | 0x03 | PORTA_PORT | Port A interrupt |
| 4 | 0x04 | PORTB_PORT | Port B interrupt |
| 5 | 0x05 | PORTC_PORT | Port C interrupt (1) |
| 6 | 0x06 | RTC_CNT | Real-Time Counter interrupt |
| 7 | 0x07 | RTC_PIT | Periodic Interrupt Timer interrupt (in RTC peripheral) |
| 8 | 0x08 | TCA0_OVF<br/>TCA0_LUNF | Normal: Timer Counter Type A Overflow interrupt.<br/>Split: Timer Counter Type A Low Underflow  interrupt. |
| 9 | 0x09 | TCA0_HUNF | Normal: Unused.<br/>Split: Timer/Counter Type A High Underflow. |
| 10 | 0x0A | TCA0_CMP0<br/>TCA0_LCMP0 | Normal: Timer/Counter Type A Compare Channel 0 interrupt.<br/> Split: Timer/Counter Type A Low byte Compare Channel 0 interrupt.
| 11 | 0x0B | TCA0_CMP1<br/>TCA0_LCMP1 | Normal: Timer/Counter Type A Compare Channel 1 interrupt.<br/>Split: Timer/Counter Type A Low byte Compare Channel 1 interrupt. |
| 12 | 0x0C | TCA0_CMP2<br/>TCA0_LCMP2 | Normal: Timer/Counter Type A Compare Channel 2 interrupt.<br/>Split: Timer/Counter Type A Low byte Compare Channel 2 interrupt. |
| 13 | 0x0D | TCB0_INT | Timer Counter Type B Capture interrupt
| 14 | 0x0E | TCD0_OVF | Timer/Counter Type D Overflow interrupt
| 15 | 0x0F | TCD0_TRIG | Timer/Counter Type D Trigger interrupt
| 16 | 0x10 | AC0_AC | Analog Comparator interrupt
| 17 | 0x11 | ADC0_RESRDY | Analog-to-Digital Converter Result Ready interrupt
| 18 | 0x12 | ADC0_WCOMP | Analog-to-Digital Converter Window Compare interrupt
| 19 | 0x13 | TWI0_TWIS | Two-Wire Interface/I 2 C Client interrupt
| 20 | 0x14 | TWI0_TWIM | Two-Wire Interface/I 2 C Host interrupt
| 21 | 0x15 | SPI0_INT | Serial Peripheral Interface interrupt
| 22 | 0x16 | USART0_RXC | Universal Asynchronous Receiver-Transmitter Receive Complete interrupt
| 23 | 0x17 | USART0_DRE | Universal Asynchronous Receiver-Transmitter Data Ready interrupt
| 24 | 0x18 | USART0_TXC | Universal Asynchronous Receiver-Transmitter Transmit Complete interrupt
| 25 | 0x19 | NVMCTRL_EE | Nonvolatile Memory EEPROM Ready interrupt

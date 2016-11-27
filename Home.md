**Welcome to the WiWan wiki!**

**1. Hardware overview:**
  - Base on RFM69H module and STM32F030 MCU from ST.
  - 1 UART for interface.
  - 2 LED indicator incoming data and sending data.

**2. Software feature:**
  - Support WiWan low-level protocol.
    + Ping command.
    + Scan device command.
    + Send data command.
    + Get data command.
  - Support WiWan high-level protocol.
    + Make network base on ID/Device Type/Device index.
    + Send and receive data command.
  - Maximum data length is 32 bytes.  
  - 12 byte MAC add base on STM32F0 MCU.
  - Support repeater and mesh-network for long range.
  - Enable/Disable repeater function.
  - Interface base on UART, easy to control.
  - Default UART baud rate is 115200 kbps, 8 bits, no parity.

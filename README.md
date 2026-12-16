# orangecrab4pi

An ECP5 board in the Raspberry Pi Zero form factor, based on
[OrangeCrab r0.2.1](https://orangecrab-fpga.github.io/orangecrab-hardware/)
([OSHWA AU000015](https://certification.oshwa.org/au000015.html)) and
ecp5496boards 1.2.

The Raspberry Pi header exposes I2C, SPI, UART, and GPIO driven by FPGA
gateware. See the [connector mapping](documentation/connector-mapping.svg).

The analog PMOD header exposes A0–A3 on pins 1–4, A4 and A5 on pins 7 and 8,
and AREF on pin 9. Pin 10 is unconnected. Pins 5 and 11 are ground,
and pins 6 and 12 supply 3.3 V.

## Licence

Hardware is licensed under CERN OHL v1.2.

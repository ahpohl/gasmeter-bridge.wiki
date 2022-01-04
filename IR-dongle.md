# IR dongle for gas meter readout

## Overview

There are at least two versions of the diaphragm gas volume meter. The .01 m³ digit of the number counter has a shiny sticker on the number six. In older gas meters, this sticker is magnetic, whereas in newer models it is not. The magnetic plate can be detected with a reed switch or a very sensitive magnetometer used in mobile phones. And indeed the first version of this project used the [SparkFun 3-axis magnetometer](https://www.sparkfun.com/products/retired/12670) to detect a full revolution of the digit wheel. Last year my gas meter was replaced with the newer gas meter version which is not magnetic anymore.

## Hardware

The IR dongle is built around an Atmel atmega328p microcontroller used in many Arduinos and a FTDI FT323RL USB-to-TTL converter chip.  

## Firmware

The firmware is written in plain AVR C and does not depend on the Arduino core. Thanks to the bootloader, the firmware can be easily uploaded via USB. The communication protocol is based on the [Aurora protocol](https://github.com/ahpohl/libabbaurora/blob/master/docs/pdf/AuroraCommunicationProtocol_4_2.pdf) with fixed lengths binary packets.

Set the volume counter:
```
Send: volume encoded as 32-bit float value (b3-b0)
          0     1     2     3     4     5     6     7  
      -------------------------------------------------
Byte  | 0x01 |  -  | b3  | b2  | b1  | b0  | CRC | CRC |
      -------------------------------------------------

Answer:
          0      1     2     3     4     5     6  
      ---------------------------------------------
Byte  | State |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------
```
Measure request to the DSP:
```
Send:
          0      1     2     3     4     5     6     7  
      ---------------------------------------------------
Byte  | 0x02 | type |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------------

Type: 1 volume meter reading [m³]
      2 Temperature [°C]
      3 Humidity [%relH] 

Answer: value encoded as 32-bit float (b3-b0)
          0      1     2     3     4     5     6   
      ---------------------------------------------
Byte  | State | b3  | b2  | b1  | b0  | CRC | CRC |
      ---------------------------------------------
```

## Schematic and board layout

The IR dongle is built around an Atmel atmega328p microcontroller used in many Arduinos and a FTDI FT323RL USB-to-TTL converter chip. I designed the circuit and board using the popular [EAGLE sofware](https://www.autodesk.com/products/eagle/free-download) from Autodesk.

![Gasmeter dongle schematic](resources/schematic.png)

The final board layout looks like this:

![Board layout](resources/board_layout.png)

Bill of materials with order numbers from [Reichelt Elektronik](https://www.reichelt.de/) required to build the circuit:

| Quantity | Type | Value | Package | Order No. |  
| --- | --- | --- | --- | --- |
| 1 | FT232RL USB to UART | | SSOP-28 | FT 232 RL |
| 1 | LM324 Operational amplifier | | DIP-14 | LM 324 N |
| 1 | IC socket | 14 pin | DIP-14 | GS 14P |
| 1 | Pin header | 40 pin | RM2.54 | BKL 10120206 |
| 1 | USB panel socket | | USB-B | USB BW |
| 1 | Potentiometer | 10K | 10mm | PT 10-L 10K |
| 1 | Phototransistor | 730...1120nm | THT-3mm | SFH 309 FA |
| 1 | LED green | 20 mcd | THT-5mm | KBT L-7113GD |
| 1 | Transistor NPN | 0.8A | TO-92 | BC 337-25 |
| 1 | EMC ferrite filter | 90R | | BEAD 4-90 |
| 1 | Film Capacitor | 10nF | RM5.0 | MMK 10N 250 |
| 3 | Ceramic capacitor | 100nF | RM5.0 | KERKO 100N |
| 1 | Ceramic capacitor | 10nF | RM2.5 | KERKO 10N |
| 1 | Capacitor | 4.7 µF | RM2.5 | M-A 4,7U 50-2 |
| 2 | Capacitor | 1 µF | RM2.5 | M-A 1,0U 250 |
| 1 | Resistor | 2M | 0207 | METALL 2,00M |
| 1 | Resistor | 100K | 0207 | METALL 100K |
| 3 | Resistor | 13K | 0207 | METALL 13,0K |
| 1 | Resistor | 10K | 0207 | METALL 10,0K |
| 1 | Resistor | 270R | 0207 | METALL 270 |
| 1 | ABS case enclosure | | 129x40x26 mm | SP 2090 SW |
| 1 | Photo PCB, single-sided | | 160x100 mm | BEL 160X100-1 |

## Firmware

The microcontroller firmware is written in plain AVR C and does not depend on the Arduino core. Thanks to the bootloader, the firmware can be easily uploaded via USB.

## Serial protocol

The communication protocol between the host and the microcontroller firmware is based on the [Aurora protocol](https://github.com/ahpohl/libabbaurora/blob/master/docs/pdf/AuroraCommunicationProtocol_4_2.pdf) found in PowerOne Aurora solar inverters with fixed lengths binary packets. The gasmeter protocol implements only a few commands to clear, set and read the volume.

```
Send: transmission message 6 bytes + 2 byte checksum
         0     1     2     3     4     5     6     7  
      -------------------------------------------------
Byte  | Cmd | B1  | B2  | B3  | B4  | B5  | CRC | CRC |
      -------------------------------------------------

Receive: answer message 5 bytes + 2 byte checksum 
          0      1     2     3     4     5     6  
      ---------------------------------------------
Byte  | State | B1  | B2  | B3  | B4  | CRC | CRC |
      ---------------------------------------------
```

### Clear the volume counter

```
Send:
          0     1     2     3     4     5     6     7  
      --------------------------------------------------
Byte  | 0x01 |  -  |  -  |  -  |  -  |  -  | CRC | CRC |
      --------------------------------------------------

Receive:
          0      1     2     3     4     5     6  
      ---------------------------------------------
Byte  | State |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------
```

### Set the volume counter

```
Send: volume encoded as 32-bit integer value (b3-b0)
          0     1     2     3     4     5     6     7  
      --------------------------------------------------
Byte  | 0x02 |  -  | b3  | b2  | b1  | b0  | CRC | CRC |
      --------------------------------------------------

Receive:
          0      1     2     3     4     5     6  
      ---------------------------------------------
Byte  | State |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------
```

### Set threshold levels

```
Send: low and high levels as 16-bit integer values
          0     1     2     3     4     5     6     7  
      --------------------------------------------------
Byte  | 0x03 |  -  | l1  | l0  | h1  | h0  | CRC | CRC |
      --------------------------------------------------
                   |    low    |    high   |  
Receive:
          0      1     2     3     4     5     6  
      ---------------------------------------------
Byte  | State |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------
```

### Measure request

```
Send:
          0      1     2     3     4     5     6     7  
      ---------------------------------------------------
Byte  | 0x04 | type |  -  |  -  |  -  |  -  | CRC | CRC |
      ---------------------------------------------------

Type: 1 volume meter reading [m³]
      2 temperature [°C]
      3 humidity [%relH]
      4 raw IR value

Receive: value encoded as 32-bit integer (b3-b0)
          0      1     2     3     4     5     6   
      ---------------------------------------------
Byte  | State | b3  | b2  | b1  | b0  | CRC | CRC |
      ---------------------------------------------
```
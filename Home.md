# Gasmeter hardware

The Gasmeter dongle is built around an Atmel ATmega328P microcontroller used in many Arduinos. The board also includes a DHT22 temperature & humidity sensor, although the firmware currently does not support it. The IR sending diode and receiving phototransistor are mounted on the top side, but are bent through holes to point to the bottom side where the gas meter counter mechanic is located. The device uses a FTDI FT323RL USB-to-TTL converter chip for communication with the host and is USB bus powered.  

<img alt="Gasmeter hardware" src="https://github.com/ahpohl/gasmeter/wiki/resources/board.jpg" width=50%%>

# Schematic

The circuit and board was designed with the popular [EAGLE sofware](https://www.autodesk.com/products/eagle/free-download) from Autodesk.

<img alt="Gasmeter dongel schematic" src="https://github.com/ahpohl/gasmeter/wiki/resources/schematic.png"%>

# Board layout

Gerber files for PCB manufacturing are provided in the resources section on the main repository. The board layout looks like this:

<img alt="Board layout" src="https://github.com/ahpohl/gasmeter/wiki/resources/board_layout.png" width=50%>

# Bill of materials

Here is a provisional bill of materials with order numbers from German distributor [Reichelt Elektronik](https://www.reichelt.de/). The IR diode SFH 4346 from Osram is not available anymore, but could be substituted with any 940 nm diode. 

| Quantity | Type | Value | Package | Order No. |  
| --- | --- | --- | --- | --- |
| 1 | RS232 interface bridge |12 Mbit/s | SSOP-28 | FT232RNL |
| 1 | 8-bit ATMega AVR microcontroller | 32 KB |PDIP-28 |ATMEGA 328P-PU |
| 1 | Temperature & Humidity Sensor | -40 - 80°C | RM2.54 |DEBO DHT 22 |
| 1 | Phototransistor | 730...1120nm | THT-3mm |SFH 309 FA |
| 1 | Infrared diode | 940 nm | THT-3mm | SFH 4346 |
| 1 | LED green | 20 mcd | THT-5mm | KBT L-7113GD |
| 1 | LED red | 45 mcd |THT-5mm | KBT L-7113ID |
| 1 | Transistor NPN | 0.8A | TO-92 | BC 337-40 |
| 1 | EMC ferrite filter | 10...100 MHz | 7.0 x 3.7 mm | BEAD 4-90 |
| 1 | Inductor | 10 µH | 4.0 mm | SMCC 10µ |
| 1 | Film Capacitor | 10nF | RM5.0 | MMK 10N 100 |
| 6 | Ceramic capacitor | 100nF | RM5.0 | KERKO 100N |
| 1 | Ceramic capacitor | 10nF | RM2.5 | KERKO 10N |
| 1 | Electrolyte capacitor | 4.7 µF | RM2.5 | M-A 4,7U 50-2 |
| 1 | Resistor | 2M | 207 | METALL 2,00M |
| 4 | Resistor | 13K | 207 | METALL 13,0K |
| 3 | Resistor | 270R | 207 | METALL 270 |
| 1 | Universal housing | | 62 x 112 x 31 mm | 1591BTBU |
| 1 | Pin header | 40 pin | RM2.54 | BKL 10120206 |
| 1 | IC socket | 28 pin | 2 x 14 | GS 28P-S |
| 1 | USB panel socket | | USB-B | USB BW |
| 1 | Box connector, straight | 10 pin | 2 x 5 | WSL 10G |
| 1 | Short-stroke key | 12 V, 0.05 A | 6 x 6 mm | TASTER 3301 |
| 1 | Photo PCB, single-sided | 35 µm | 160x100 mm | BEL 160X100-1 |

# Firmware

## Configure FT232RL

```
./ft232r_prog --dump

ft232r_prog: version 1.25, by Mark Lord.
       eeprom_size = 128
         vendor_id = 0x0403
        product_id = 0x6001
      self_powered = 0
     remote_wakeup = 1
suspend_pull_downs = 0
     max_bus_power = 90 mA
      manufacturer = FTDI
           product = FT232R USB UART
         serialnum = AB0KRTWW
   high_current_io = 0
  load_d2xx_driver = 0
      txd_inverted = 0
      rxd_inverted = 0
      rts_inverted = 0
      cts_inverted = 0
      dtr_inverted = 0
      dsr_inverted = 0
      dcd_inverted = 0
       ri_inverted = 0
           cbus[0] = TxLED
           cbus[1] = RxLED
           cbus[2] = Clk12
           cbus[3] = PwrEn
           cbus[4] = Sleep
No change from existing eeprom contents.
```

## Bootloader

A fresh CPU does not contain a boot loader and firware upload via USB does not work out of the box. Hence the board is fitted with a ICSP header with Buspirate pin layout. The Optiboot bootloader compiled for the atmega328 µC is provided in the resources section and can be flashed from the firmware folder with:

```
make bootloader
```

## Firmware upload via USB

```
make upload
```



The firmware is written in plain AVR C and does not depend on the Arduino core.

# Serial protocol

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

## Clear the volume counter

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

## Set the volume counter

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

## Set threshold levels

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

## Measure request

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
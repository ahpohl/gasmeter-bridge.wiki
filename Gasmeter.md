# Overview

There are at least two versions of the diaphragm gas volume meter. The .01 m³ digit of the number counter has a reflective sticker on the number six. In older gas meters, this sticker is magnetic, whereas in newer models it is not. The magnetic sticker can be detected with a reed switch or a very sensitive magnetometer used in mobile phones. And indeed the first version of this project used the [SparkFun 3-axis magnetometer](https://www.sparkfun.com/products/retired/12670) to detect a full revolution of the .01 m³ digit wheel.

Last year my gas meter was replaced with the newer gas meter version which is not magnetic anymore. Hence I had to replace the magnetometer with a new device able to capture the revolution of the non-magnetic disc. The new device uses an infrared LED and a phototransistor mounted on the meter panel. The IR dongle looks like this when mounted on the gas meter:

![gasmeter](resources/gasmeter.jpg)

# Installation

The Gasmeter daemon can be installed from source or through the Arch Linux package manager (no .deb package yet). 

From source:
```
git clone https://github.com/ahpohl/gasmeter.git
make
sudo make install
```
Arch Linux package:
```
yaourt -S gasmeter
```
# Configuration

The gas meter is configured through its own configuration file:
```
# log level any combination of config, json, mosquitto, serial and raw (separated by comma)
#log_level config,json

# Serial device of IR dongle
serial_device /dev/ttyUSB0

# MQTT broker hostname or IP address 
mqtt_broker localhost

# MQTT port, usually 1883 for plain connections and 8883 for TLS encrypted connections
mqtt_port 1883

# MQTT topic to publish the output to
mqtt_topic gasmeter

# MQTT password authentication (optional)
#mqtt_user mqtt
#mqtt_password mqtt

# MQTT TLS connections (optional)
# either CA file or CA path must be given in order to enable TLS
# if both are given, then CA file takes preference
#mqtt_tls_cafile /etc/ssl/certs/ca-certificates.crt
#mqtt_tls_capath /etc/ssl/certs

# gas tariff, i.e basic rate per year and price per kWh
gas_rate 261.80
gas_price 0.0583

# gas conversion factor = gross calorific value x dimensionless number
# gas energy [kWh] = gas volume [m³] x gas conversion factor [kWh*m-3]
gas_factor 10.835

# current gas meter reading [m³]
# optional: force setting new meter reading if the saved value in the device EEPROM 
# is larger than the value given here
gas_meter 68.86
#gas_force 1

# threshold levels of IR sensor for detection of one counter revolution
# adjust after reading raw values
level_low 750
level_high 900
```

# Setting the threshold levels

When the reflective disc on the 0.01 m³ dial passes the phototransistor, the reflected light gradually increases until it reaches a maximum and decreases to a baseline level afterwards. The volume counter should only increase by one during this process. The counting algorithm simulates a Schmitt trigger and introduces a hysteresis. Only when the raw value is higher than the threshold `level_high` and lower than threshold `level_low` the counter increases. The counting algorithm expressed in pseudo code looks like this:
```
if raw_value is greater than level_high then
  hysteresis is true 
else if raw_value < level_low and hysteresis equals true then
  increase volume counter by one
  hysteresis is false
```
Hence the threshold level low needs to be set slightly above the baseline and level high below the maximum of the raw IR value. To find the right threshold levels of your device, you need to record the raw output of the phototransistor by setting `debug_level = raw`. Plotting the raw IR values gives a diagram like this (the gnuplot script is provided in the resources folder):
```
gasmeter --config gasmeter.conf | tee ir.log
gnuplot < sensor.gnuplot > ir.png
```
![IR_raw](resources/ir_raw.png)

The larger the difference between the baseline and the maximum, the better the tolerance against noise and variations in reflected light intensity. Here the baseline is around 600 and the maximum at 950-1000 and a low level of 750 and high level of 900 works well.

# Hardware

The IR dongle is built around an Atmel atmega328p microcontroller used in many Arduinos and a FTDI FT323RL USB-to-TTL converter chip.  

# Firmware

The firmware is written in plain AVR C and does not depend on the Arduino core. Thanks to the bootloader, the firmware can be easily uploaded via USB.

# Serial protocol

The communication protocol is based on the [Aurora protocol](https://github.com/ahpohl/libabbaurora/blob/master/docs/pdf/AuroraCommunicationProtocol_4_2.pdf) with fixed lengths binary packets:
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
## Commands
Clear the volume counter:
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
Set the volume counter:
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
Set threshold levels:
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
Measure request to the DSP:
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
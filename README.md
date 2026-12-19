# ESP32 RGB Controller with WLED software

This project can show RGB colors based on temperature and fan RPM values via WLED and Home Assistant  

## Included files

- Home Assistant yaml automation file for fan RPM to RGB (make sure to replace with your own values)
- Home Assistant yaml automation file for temperature to RGB (make sure to replace with your own values)
- PCB for reference
- Schematic in svg file format

## Features

- 10 independent GPIO channels
- 1 included DS18B20+ temperature sensor for monitoring PCB load temperature

GPIO Channels:

- CH 1 - GPIO 1
- CH 2 - GPIO 3
- CH 3 - GPIO 19
- CH 4 - GPIO 18
- CH 5 - GPIO 16
- CH 6 - GPIO 4
- CH 7 - GPIO 33
- CH 8 - GPIO 25
- CH 9 - GPIO 26
- CH 10 - GPIO 27

### 🎬 Watch the YouTube video 👇

[![Watch the video](thumbnail.png)](https://youtu.be/7K18P6LXwe4)

## Schematic

![Schematic](schematic.svg)

## Components from TME used in this project:
https://www.tme.com/

| Reference | Component | Manufacturer |
|:---|:---|:---|
| U2 U3 U4 | SN74AHCT125DR Quadruple Bus Buffer SO14 | Texas Instruments |
| C1 C4 C5 C6 | VJ1206Y104KXACW1BC MLCC 1206 0.1uf 50V  | Vishay |
| C2 C3 | GRM31CR71C106KA12L MLCC 1206 16uf 25V  | Murata |
| C7 | UHE1C102MPD1TD Elko 1000uF 16V | Nichicon |
| Q1 | DS18B20+ temp sensor | Analog Devices |
| D1 D2 | Shottky diode SS24T3G | Onsemi |
| F1 | APM-2A | Optifuse |
| F2 | 0ZCH0075FF2G PTC 8V 750mA | Bel Fuse |
| LED1 | OSR51206C1E 1206 Red LED | Optosupply |
| LED2 | OSB51206C1E 1206 Blue LED | Optosupply |
| R2 R5 R6 R7 R8 R9 R10 R11 R12 R13 | 62R 0.25W 1206 | Yageo |
| R3 | 4.7k 0.25W 1206 | Yageo |
| R1 R14 R15 | 10k 0.25W 1206 | Yageo |
| R4 | 2k2 0.25W 1206 | Yageo |
| J1 J2 |  2.54mm 1x2 male pin header | Connfly |
| J3 J4 J5 J6 J7 J8 J9 J10 J11 J12 | 2.54mm 1x3 male pin header | Connfly |
| J13 | B2P-VH 3.96mm 1x2 / VHR-2N housing / SVH-21T-P1.1 pin | JST |
| J14 J15 J16 J17 J18 | DS1031-01-1*10P8BV31-3A 1.27mm 1x10 male pin header | Connfly |

## Components from Aliexpress used in this project:
https://www.aliexpress.com

| Reference | Component | Manufacturer |
|:---|:---|:---|
| U1 | ESP32 DevKit V1 | Generic |
| * | PCB mount Mini Fuse Holder | Generic |
| * | 1.27mm closed jumper | Generic |

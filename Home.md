# Tutorial_13 :RTC1307 

---

## 1.Introduction to RTC_DS1307
This guide explores the DS1307 Real Time Clock (RTC) module, an element for precise timekeeping in a wide range of electronic systems. Commonly used in devices such as computers and servers, the DS1307 delivers dependable timekeeping through its built-in controller, quartz crystal resonator, and oscillator. In this guide, we'll examine its internal design, key technical features, interfacing techniques, and applications, showcasing how it maintains accuracy even with minimal power consumption.
[For more details, Click here](https://www.analog.com/media/en/technical-documentation/data-sheets/ds1307.pdf)
This is How a typical RTC_DS1307 module looks like:

---

<p align="center">
  <img src="https://5.imimg.com/data5/SELLER/Default/2025/1/481522642/UM/NW/JZ/3266212/ds1307-rtc-i2c-module-at24c32-without-battery-1000x1000.jpg" width="500">
</p>
<p align="center"><i>Figure: RTC_DS1307 Module</i></p>

---
## 2.RTC_DS1307 Pins and Wiring
- Pins 1&2(x1 and x2): The crystal oscillator must be allied to these two pins.
- Pin3(V-Bat): This pin is connected to the battery’s Positive terminal which means it is a backup input supply for any normal 3 Volts lithium cell to keep precise timekeeping once the main power supply to the device is disrupted
- Pin4(Gnd): It is the GND pin or negative power input pin of the RTC IC.
- Pin5&6(SDA and SCL): The SCL pin is a CLK input I2C serial communication pin used for synchronizing the movement of data on the serial interface whereas the SDA pin is mainly used for the data I/O for the I2C serial interface
- Pin7(SQW/Out): This pin is used for obtaining square wave frequencies like; 1Hz, 4kHz, 8 kHz, (or) 32 kHz & is programmatically possible.
- Pin8(Vcc): +ve Power input of 5 volts.

<p align="center">
  <img src="https://tse3.mm.bing.net/th/id/OIP.ovWFxo4JfAl7XTtfABvQSgHaDx?pid=Api&P=0&h=180" width="500">
</p>
<p align="center"><i>Figure: RTC_DS1307 Pin Diagram </i></p>

---
## 3.RTC_DS1307 Library
To include RTC_DS1304 header file in your code, you need to add following lines in your code :  
`#include "lib/rtc_ds1307.h"`  
You can also find sources for RTC_DS1307 library here [RTC_DS1307 Lib](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/blob/main/os/lib/rtc_ds1307.c)
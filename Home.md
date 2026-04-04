# Tutorial_13 :RTC1307 

---

## Introduction to RTC_DS1307
- This guide explores the DS1307 Real Time Clock (RTC) module, an element for precise timekeeping in a wide range of electronic systems. Commonly used in devices such as computers and servers, the DS1307 delivers dependable timekeeping through its built-in controller, quartz crystal resonator, and oscillator. In this guide, we'll examine its internal design, key technical features, interfacing techniques, and applications, showcasing how it maintains accuracy even with minimal power consumption.
[For more details, Click here](https://www.analog.com/media/en/technical-documentation/data-sheets/ds1307.pdf)
This is How a typical RTC_DS1307 module looks like:

---

<p align="center">
  <img src="https://www.electronicwings.com/storage/PlatformSection/TopicContent/438/description/DS1307_RTC_Pin_Details.jpg" width="500">
</p>
<p align="center"><i>Figure: RTC_DS1307 Module</i></p>

## RTC_DS1307 Pins and Wiring
- Pins 1&2(x1 and x2): The crystal oscillator must be allied to these two pins.
- Pin3(V-Bat): This pin is connected to the battery’s Positive terminal which means it is a backup input supply for any normal 3 Volts lithium cell to keep precise timekeeping once the main power supply to the device is disrupted
- Pin4(Gnd): It is the GND pin or negative power input pin of the RTC IC.
- Pin5&6(SDA and SCL): The SCL pin is a CLK input I2C serial communication pin used for synchronizing the movement of data on the serial interface whereas the SDA pin is mainly used for the data I/O for the I2C serial interface
- Pin7(SQW/Out): This pin is used for obtaining square wave frequencies like; 1Hz, 4kHz, 8 kHz, (or) 32 kHz & is programmatically possible.
- Pin8(Vcc): +ve Power input of 5 volts.

<table>
<tr>

<td align="left">
  <img src="<table>
<tr>

<td align="left">
  <img src="https://www.elprocus.com/wp-content/uploads/2013/06/RTC-DS13071.png" width="300">
  <p><i>Pin Diagram of RTC_DS1307</i></p>
</td>

<td align="right">
  <img src="https://arduinogetstarted.com/images/tutorial/arduino-ds1307-real-time-clock-wiring-diagram.jpg" width="300">
  <p><i>Right Image</i></p>
</td>

</tr>
</table>" width="300">
  <p><i>Left Image</i></p>
</td>

<td align="right">
  <img src="../wiki-images/image2.png" width="300">
  <p><i>Right Image</i></p>
</td>

</tr>
</table>
---

## 🧠 Concept Overview
Explain the concept in simple words:
- What is it?
- Why is it used?
- Where is it used?

---

## ⚙️ API / Functions Used

| Function | Description |
|----------|------------|
| `function_name()` | Description |
| `function_name()` | Description |

---

## 🧩 Code

```c
// Write your code here
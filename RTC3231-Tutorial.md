Let's understand how RTC_DS1307 and RTC3231 are different:  
* DS3231 RTC module is best for tutorials, whereas DS1307 RTC module is less preferred due to lower accuracy.
* DS3231 is highly accurate and stable, whereas DS1307 can drift over time and cause errors.
* DS3231 works with both 3.3V and 5V systems, whereas DS1307 mainly supports 5V systems.
* DS3231 does not require manual adjustment, whereas DS1307 may need correction due to time drift.
* DS3231 includes extra features like alarms and temperature sensing, whereas DS1307 only provides basic RTC functions.
* DS3231 is slightly more expensive but reliable, whereas DS1307 is cheaper but less dependable.

# 1 Introduction to RTC_DS3231:  
The DS3231 RTC module is a highly accurate real-time clock used to keep track of date and time in electronic projects. It has a built-in temperature-compensated oscillator, which ensures precise timekeeping with minimal drift. The module communicates using the I2C protocol and can continue running even during power loss using a backup battery. Due to its reliability and ease of use, it is commonly used in tutorials, digital clocks, and IoT applications.  

For more details, refer this [RTC3231 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf)  

<p align="center">
<img width="760" height="543" alt="image" src="https://github.com/user-attachments/assets/d9b78e1c-d940-49b7-9c6e-de5ed654aec2" />
</p>
<p align="center">
<em> Figure: RTC3231 Module</em>
</P> 

---

# 2 RTC3231 Pinout Details:  

<p align="center">
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d697e25a-3ea5-4ba0-b80b-70b3edb0343a" />
</p?  


****Pin Description:****

| Pin No. | Name  | Function |
|----------|----------|----------|
| PIN 1    | 32kHz     | 32.768 kHz output|
| PIN 2| VCC| Power supply (2.3V–5.5V)|
| PIN 3| INT/SQW     | Interrupt / square wave output|
| PIN 4| RST   | Reset (active LOW)|
| PIN 5-12| NC     | NO CONNECTION(GND)|
| PIN 13 | GND     | GROUND|
| PIN 14| VBAT     | BACKUP BATTERY INPUT|
| PIN 15-16| SDA/SCL     | I2C data and clock lines|
---

# 3 RTC3231 Wiring Connections  
* VCC → 5V: Powers the RTC module
* GND → GND: Common ground
* SDA (Data line) → A4 (I2C data pin)
* SCL (Clock line) → A5 (I2C clock pin)

#  4 RTC3231 Library:  

In order to use RTC3231 Module, you need to inlcude following lines in your code:  

```
#include "lib/rtc_ds3231.h"  
```
3.1 :  rtc3231_begin():  
Declaration:  
`rtc1307_begin(const struct i2c_master_driver * i2c_port, mos_uint32_t i2c_baud, mos_uint8_t mode)`  



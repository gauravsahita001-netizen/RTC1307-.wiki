Let's understand how RTC_DS1307 and RTC3231 are different:  
* DS3231 RTC module is best for tutorials, whereas DS1307 RTC module is less preferred due to lower accuracy.
* DS3231 is highly accurate and stable, whereas DS1307 can drift over time and cause errors.
* DS3231 works with both 3.3V and 5V systems, whereas DS1307 mainly supports 5V systems.
* DS3231 does not require manual adjustment, whereas DS1307 may need correction due to time drift.
* DS3231 includes extra features like alarms and temperature sensing, whereas DS1307 only provides basic RTC functions.
* DS3231 is slightly more expensive but reliable, whereas DS1307 is cheaper but less dependable.

# Introduction to RTC_DS3231:  
The DS3231 RTC module is a highly accurate real-time clock used to keep track of date and time in electronic projects. It has a built-in temperature-compensated oscillator, which ensures precise timekeeping with minimal drift. The module communicates using the I2C protocol and can continue running even during power loss using a backup battery. Due to its reliability and ease of use, it is commonly used in tutorials, digital clocks, and IoT applications.  

For more details, refer this [RTC3231 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf)  

<p align="center">
<img width="760" height="543" alt="image" src="https://github.com/user-attachments/assets/d9b78e1c-d940-49b7-9c6e-de5ed654aec2" />
</p>
<p align="center">
<em> Figure: RTC3231 Module</em>
</P> 

---

# RTC3231 Library:  

In order to use RTC3231 Module, you need to inlcude following lines in your code:  

`#include "lib/rtc_ds3231.h"`  


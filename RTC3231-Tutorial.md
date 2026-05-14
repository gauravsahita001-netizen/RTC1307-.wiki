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
## 4.1 rtc3231_begin():  
Declaration:  
`rtc1307_begin(const struct i2c_master_driver * i2c_port, mos_uint32_t i2c_baud, mos_uint8_t mode)`  
First step is to initialise the RTC_DS1307, which holds the all the essential data required by RTC_DS1307 lib function 

```
rtc3231_begin()
```  

In above declaration we used the rtc137_begin function, which initialises the RTC module and pre-defined function for more you can the library of rtc1307 in **os/lib/rtc_ds1307.c** .

There are 3 parameters which should be passed to the function:  
* I2C Port Select: Initialise RTC module using I2C pins  
* baud_rate: sets I2C communication speed  
* set mode: SQW/OUT (either sqarewaves of 1kHz, 4kHz,8kHz,32kHz or Output 0/1)  
 
This lib supports different output modes:  
   
1.RTC3231_INT_ENABLE  
2.RTC3231_OUT_ONE  
3.RTC3231_SQR_1kHz   
4.RTC3231_SQR_4kHz   
5.RTC3231_SQR_8kHz   
6.RTC3231_SQR_32kHz_ENABLE  

Example:  
```
         rtc1307_begin(&I2cMaster, 100000, RTC1307_INT_ENABLE);  
```  
## 4.3 Set Time and Date Function:  
  
         rtc1307_setTime()     
         rtc1307_setDate()  
 
Above Function is used to set the initial Time and Date. 

Example:  
  
	rtc3231_setTime(11,15,0); // initial time 11:15:00   
	rtc3231_setDate(3,18,5,22); // inital date 18/05/2022 Day-Wednesday   

---
## 4.4 Get Date and Time Function:  
        
        rtc3231_getDate();
        rtc3231_getTime();

Above function reads the current date and time respectively.  

Example:    

For current Date:  
  
        rtc3231_getDate(&day, &date, &month, &year); // Reads the current date from RTC  

For current Time:  

        rtc3231_getTime(&hour, &minute, &second);  //Reads the current time from RTC  

*  where, &day &date and all parameters are pointers. Values are stored in these variables.  
---
## 4.5 Alarm Function: 

In RTC3231, there is an alarm functionality too. There is 2 alarms Alarm1 and Alarm2.  

### 4.5.1 Set Alarm Function:  

**Alarm1:   **
```
   rtc3231_setAlarm1(mode, date_day, hour, minute, second);
```  

Modes of Alarm1:  
1. Alarm once per second  
```
    RTC3231_ALARM1_MODE0
```
2. Alarm when seconds match  
```
    RTC3231_ALARM1_MODE1
```

3. Alarm when minutes and seconds match  
```
    RTC3231_ALARM1_MODE2
```
4. Alarm when hours, minutes, and seconds match  
```
    RTC3231_ALARM1_MODE3
```
5. Alarm when hours, minutes, and seconds match  
```
    RTC3231_ALARM1_MODE4
```
6. Alarm when day, hours, minutes, and seconds match  
```
    RTC3231_ALARM1_MODE5
```

---
**Alarm2:   **
```
   rtc3231_setAlarm2(mode, date_day, hour, minute, second);
```  

Modes of Alarm2:  
1. Alarm once per minute (00 seconds of every minute)  
```
    RTC3231_ALARM2_MODE0
```
2.  Alarm when minutes match  
```
    RTC3231_ALARM2_MODE1
```

3. Alarm when hours and minutes match  
```
    RTC3231_ALARM2_MODE2
```
4. Alarm when date, hour, and minutes match  
```
    RTC3231_ALARM2_MODE3
```
5. Alarm when day, hours, and minutes match  
```
    RTC3231_ALARM2_MODE4
```
### 4.5.2 ds3231_isAlarmExpired(alarmNumber): 
 
Checks if the chosen alarm has triggered (i.e. is expired).  

Example:  
```
if (ds3231_isAlarmExpired(1)) {
    // Alarm1 has fired
    // Do your task here (e.g., toggle LED, log event)

    // Clear flags so it can trigger again  
    // When you want a **recurring** alarm  
    ds3231_clearAlarmFlags(); 
}
```  
```
if (ds3231_isAlarmExpired(1)) {
    // Alarm1 has fired
    // Do your task here (e.g., toggle LED, log event)

    // reset the respective alarm to reconfig    
    // when you want a **one-shot** alarm
       ds3231_resetAlarm(1);   
}  
```  

### 4.5.3 ds3231_resetAlarm(alarmNumber):  

Clears and resets the chosen alarm (Alarm1 or Alarm2).  

Example:  
```
// Reset Alarm1 so it can be reconfigured
ds3231_resetAlarm(1);
```  

```
// Reset Alarm2
ds3231_resetAlarm(2);
```  
### 4.5.4 ds3231_clearAlarmFlags():  

Clears alarm interrupt flags after an alarm has triggered.  

Example:  
```
ds3231_clearAlarmFlags();
```  
4.5.5 ds3231_enableAlarmInterrupt(alarmNumber):  

Enables the INT/SQW pin to output a signal when the alarm fires.  

Example:  
```
ds3231_enableAlarmInterrupt(1); // Enable Alarm1 interrupt
ds3231_enableAlarmInterrupt(2); // Enable Alarm2 interrupt
```

# 5 RTC3231 Lib Example Code:  

```c
// Declare here all header files used in the code.h , OS related files are included by default
#include "morey_os.h"
#include "Serial.h"
#include "lib/rtc_ds3231.h"
#include "util/stdlib.h"

// Declare all initialization functions of controller peripherals in the setup function below
void setup(void)
{    
	Serial.begin(9600,SERIAL_8N1);
	rtc3231_begin(&I2cMaster, 100000, RTC3231_OUT_ONE, RTC3231_SQR_32KHZ_DISABLE);
}

TASK_CREATE(rtc,"RTC");

// Delcare autostart  processes here. Atleast one process must be autostarted;
AUTOSTART_PROCESSES(&rtc);

TASK_RUN(rtc)
{
	mos_uint8_t year, month, date, day, hour, minute, second;
	static char s[5];
	
	BEGIN();
	
	Serial.constPrintln("Welcome");
	rtc3231_setTime(11,15,0);
	rtc3231_setDate(3,18,5,22);
	while(1)
	{
		Serial.constPrint("Date = ");
		
		rtc3231_getDate(&day,&date,&month,&year);
		
		itoa(date,s);
		Serial.print(s);
		Serial.write('-');
		
		itoa(month,s);
		Serial.print(s);
		Serial.write('-');
		
		itoa(year+2000,s);
		Serial.print(s);				
		
		Serial.constPrint(", Time = ");
		
		rtc3231_getTime(&hour,&minute,&second);
		
		itoa(hour,s);
		Serial.print(s);
		Serial.write(':');
		
		itoa(minute,s);
		Serial.print(s);
		Serial.write(':');
		
		itoa(second,s);
		Serial.println(s);
		
		DELAY_SEC_PRECISE(1);
	}
	END();
}  
```  
# 6 Code Explanation:  
## 6.1  Included Header Files:  

These headers bring in the operating system, serial port, RTC driver, and utility functions.

```
#include "morey_os.h"      // Core OS functions (task scheduling, delays, etc.)
#include "Serial.h"        // Serial communication functions
#include "lib/rtc_ds3231.h"// RTC DS3231 driver library
#include "util/stdlib.h"   // Utility functions (like itoa for number-to-string)
```
## 6.2  Setup Function:  

* Initialises the serial port at 9600 baud, 8 data bits, no parity, 1 stop bit.  
* Initialises the DS3231 RTC over I²C at 100 kHz, with output mode set to logic “1” and square-wave disabled.

```
void setup(void)
{    
    Serial.begin(9600,SERIAL_8N1); 
    rtc3231_begin(&I2cMaster, 100000, RTC3231_OUT_ONE, RTC3231_SQR_32KHZ_DISABLE);
}
```  
## 6.3 Task Create:  

* Creates a task named **rtc**.  
* Autostarts this task when the program runs (so it begins automatically).

```
TASK_CREATE(rtc,"RTC");
AUTOSTART_PROCESSES(&rtc);
```

## 6.4 Task Execution:  

```
TASK_RUN(rtc)
{
    mos_uint8_t year, month, date, day, hour, minute, second;
    static char s[5];
    
    BEGIN();
    
    Serial.constPrintln("Welcome");
    rtc3231_setTime(11,15,0);       // Set time to 11:15:00
    rtc3231_setDate(3,18,5,22);     // Set date: Tuesday, 18-May-2022
    
    while(1)
    {
        Serial.constPrint("Date = ");
        
        rtc3231_getDate(&day,&date,&month,&year);
        
        itoa(date,s);   Serial.print(s); Serial.write('-');
        itoa(month,s);  Serial.print(s); Serial.write('-');
        itoa(year+2000,s); Serial.print(s);
        
        Serial.constPrint(", Time = ");
        
        rtc3231_getTime(&hour,&minute,&second);
        
        itoa(hour,s);   Serial.print(s); Serial.write(':');
        itoa(minute,s); Serial.print(s); Serial.write(':');
        itoa(second,s); Serial.println(s);
        
        DELAY_SEC_PRECISE(1); // Wait exactly 1 second
    }
    END();
}
```  
What’s Happening:  

* Variables declared for time/date.  
* Prints “Welcome” once at startup.  
* Sets RTC time/date initially.  

* Inside the infinite loop:  

 Reads date from RTC (rtc3231_getDate) and prints it in DD-MM-YYYY format.

 Reads time from RTC (rtc3231_getTime) and prints it in HH:MM:SS format.

 Waits exactly 1 second before repeating.

So the task continuously prints the current date and time every second.  
## 6.5 MakeFile Content:  
```
#for Arduino_UNO Dev Board
PROJECT = rtc1307
MOREY_OS_PATH = ../../..

BOARD= ARDUINO_UNO

include $(MOREY_OS_PATH)/Makefile.include   
```  
PROJECT Macro will hold name of the Project File Name. MOREY_OS_PATH holds the location of Morey_os root directory. BOARD Macro should hold ARDUINO_UNO since we are programming for Arduino_uno board. And last line should remain the same as mentioned above.

## 6.6 Config.h File Content:  

This file declares Macros which are visible only inside the Morey_os. In every config.h

```
#ifndef CONFIG_H
#define CONFIG_H

#define COMPILER AVR_GCC
#define SERIAL_ENABLE

#endif
```   
# 7 Supplementary Code:   


This Codes Triggeres alarm at 11:16:00 hrs.  

```
// Declare here all header files used in the code.h , OS related files are included by default
#include "morey_os.h"
#include "Serial.h"
#include "lib/rtc_ds3231.h"
#include "util/stdlib.h"

// Declare all initialization functions of controller peripherals in the setup function below
void setup(void)
{    
	Serial.begin(9600,SERIAL_8N1);
	// RTC3231_INT_ENABLE -> Enables Alarm1 & Alarm2
	rtc3231_begin(&I2cMaster, 100000, RTC3231_INT_ENABLE, RTC3231_SQR_32KHZ_DISABLE); 

}

TASK_CREATE(rtc,"RTC");

// Delcare autostart  processes here. Atleast one process must be autostarted;
TASK_AUTOSTART(&rtc);

TASK_RUN(rtc)
{
	mos_uint8_t year, month, date, day, hour, minute, second;
	static char s[8];
	
	BEGIN();
	
	Serial.constPrintln("Welcome");  
	// Set the intial Time and Date 
	rtc3231_setTime(11,15,0);
	rtc3231_setDate(3,18,5,22);
    
	// Set Alarm 
	rtc3231_setAlarm1(RTC3231_ALARM1_MODE3,0,11,16,0);

	while(1)
	{
		Serial.constPrint("Date = ");
		
		// printing current Date
		rtc3231_getDate(&day,&date,&month,&year);
		
		itoa(date,s);
		Serial.print(s);
		Serial.write('-');
		
		itoa(month,s);
		Serial.print(s);
		Serial.write('-');
		
		itoa(year+2000,s);
		Serial.print(s);				
		
		Serial.constPrint(", Time = ");
		
		// printing current Time 
		rtc3231_getTime(&hour,&minute,&second);
		
		itoa(hour,s);
		Serial.print(s);
		Serial.write(':');
		
		itoa(minute,s);
		Serial.print(s);
		Serial.write(':');
		
		itoa(second,s);
		Serial.println(s);
		
		// Check Alarm 
		if(rtc3231_isExpiredAlarm1()){
			Serial.constPrintln("Alarm Triggered time: 11:16:00");
			rtc3231_resetAlarm1();
		}
		DELAY_SEC_PRECISE(1);
	}
	END();
}   


```  

MakeFile and Config File remainds same but Name of PROJECT in makefile should be same as File of Code(main.c).   

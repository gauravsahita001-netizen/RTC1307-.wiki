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
```
#include "lib/rtc_ds1307.h"
```  
You can also find sources for RTC_DS1307 library here [RTC_DS1307 Lib](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/blob/main/os/lib/rtc_ds1307.c)  
## 3.1 rtc1307_begin Function
First step is to initialise the RTC_DS1307, which holds the all the essential data required by RTC_DS1307 lib function 

```
rtc1307_begin()
```  

In above declaration we used the rtc137_begin function, which initialises the RTC module and pre-defined function for more you can the library of rtc1307 in **os/lib/rtc_ds1307.c** .

There are 3 parameters which should be passed to the function:  
* I2C Port Select: Initialise RTC module using I2C pins  
* baud_rate: sets I2C communication speed  
* set mode: SQW/OUT (either sqarewaves of 1kHz, 4kHz,8kHz,32kHz or Output 0/1)  
 
This lib supports different output modes:  
   
1.  RTC1307_OUT_ZERO     	// gives constant 0 output
2.  RTC1307_OUT_ONE     	// gives constant 1 output
3.  RTC1307_SQR_1HZ      	// gives 1kHz square wave
4.  RTC1307_SQR_4KHZ     	// gives 4kHz square wave
5.  RTC1307_SQR_8KHZ    	// gives 8kHz square wave
6.  RTC1307_SQR_32KHZ           // gives 32kHz square wave

Example:  
1. for Software I2C pins:  
    
         rtc1307_begin(&I2cSoft, 100000, RTC1307_OUT_ZERO);
         
2. for Hardware I2C pins:  
        
         rtc1307_begin(&I2cMaster, 100000, RTC1307_OUT_ZERO);
        
---       

         
## 3.2 Set Time and Date Function:  
  
         rtc1307_setTime()     
         rtc1307_setDate()  
 
Above Funtion use to set intial Time and Date. 

Example:  
  
	rtc1307_setTime(11,15,0); // initial time 11:15:00   
	rtc1307_setDate(3,18,5,22); // inital date 18/05/2022 Day-Wednesday   

---
## 3.3 Get Date and Time Function:  
        
        rtc1307_getDate();
        rtc1307_getTime();

Above function reads the current date and time respectively.  

Example:    

For current Date:  
  
        rtc1307_getDate(&day, &date, &month, &year); // Reads the current date from RTC  

For current Time:  

        rtc1307_getTime(&hour, &minute, &second);  //Reads the current time from RTC  

*  where, &day &date and all parameters are pointers. Values are stored in these variables.  
---
#  4 RTC1307 Lib Example Code  
```c
// main code

// Declare here all header files used in the code.h , OS related files are included by default
#include "morey_os.h"
#include "Serial.h"
#include "lib/rtc_ds1307.h"
#include "util/stdlib.h"

// Declare all initialization functions of controller peripherals in the setup function below
void setup(void)
{    
	Serial.begin(9600,SERIAL_8N1); // Initialize Serail Communication With 9600 Baud Rate 
	rtc1307_begin(&I2cSoft, 100000, RTC1307_OUT_ZERO); // Initialize RTC I2C Soft Communication C2->SDA  C3->SCL
}

TASK_CREATE(rtc,"RTC"); 

// Delcare autostart  processes here. Atleast one process must be autostarted;
TASK_AUTOSTART(&rtc);

TASK_RUN(rtc)
{
	mos_uint8_t year, month, date, day, hour, minute, second; 
	static char s[5]; // string buffer to store numbers after int-> string
	
	BEGIN();
	
	Serial.constPrintln("Welcome");
        // Set Starting Time and Date 
	rtc1307_setTime(11,15,0); 
	rtc1307_setDate(3,18,5,22);
        
	while(1)
	{
		Serial.constPrint("Date = ");
		
		rtc1307_getDate(&day,&date,&month,&year);
		
            // ****Date****
		itoa(date,s);  //Convert integer into String, because Serial.print() prints string
		Serial.print(s); // print the string stored in string buf
		Serial.write('-');
		
		itoa(month,s);
		Serial.print(s);
		Serial.write('-');
		
		itoa(year+2000,s);
		Serial.print(s);				
		
		Serial.constPrint(", Time = ");
		
		rtc1307_getTime(&hour,&minute,&second);
		
            //****Time****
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

---
## 4.1 Code Explanation  
---
### 4.1.1 Header Files:  
 
morey_os.h header file is compulsory to include in all codes. Since we are using Serial communication and RTC functionality, we have added Serial.h and lib/rtc_ds1307.h header files. Also util/stdlib.h is included to use itoa() function.
```
#include "morey_os.h"
#include "Serial.h"
#include "lib/rtc_ds1307.h"
#include "util/stdlib.h"
```  
### 4.1.2 Setup function:  

Next we initialize Serial communication and RTC module inside setup function. Serial.begin() is used to start serial communication at 9600 baud rate. rtc1307_begin() initializes DS1307 RTC using software I2C with 100kHz speed. RTC1307_OUT_ZERO sets the output pin of RTC to LOW.
```
void setup(void)
{    
	Serial.begin(9600,SERIAL_8N1);
	rtc1307_begin(&I2cSoft, 100000, RTC1307_OUT_ZERO);
}
```
### 4.1.3 Task-Related Function using Morey_os:    

Next we create a process named rtc. Please note PROCESS macro has two inputs. First input is name of the process and second input is string name which is useful during debugging.

```
TASK_CREATE(rtc,"RTC");
```
Next we autostart the process at system startup. Atleast one process must be autostarted.
```
TASK_AUTOSTART(&rtc);
```
Next we declare PROCESS_THREAD for rtc process. This contains the main logic of the program. All variables must be declared before BEGIN() macro. Please note variables are declared as static because Morey_os uses cooperative scheduling.
Process starts with BEGIN() macro. Serial.constPrintln() prints a constant string on serial monitor.
```
TASK_RUN(rtc)
{
	mos_uint8_t year, month, date, day, hour, minute, second;
	static char s[5];
        BEGIN();
        Serial.constPrintln("Welcome");

```
Next we set initial time and date using rtc1307_setTime() and rtc1307_setDate(). Please note these functions will reset RTC values every time controller restarts.
```
rtc1307_setTime(11,15,0);
rtc1307_setDate(3,18,5,22);
```
Next we use while(1) which is an infinite loop. Morey_os is based on cooperative threads, hence it is mandatory to use DELAY_SEC() or DELAY_SEC_PRECISE() inside infinite loop.  
```
while(1)
{
```
Next we print date on serial monitor. rtc1307_getDate() reads current date from RTC. Since Serial.print() prints strings, we use itoa() function to convert integer values into string.
```
Serial.constPrint("Date = ");

rtc1307_getDate(&day,&date,&month,&year);

itoa(date,s);
Serial.print(s);
Serial.write('-');

itoa(month,s);
Serial.print(s);
Serial.write('-');

itoa(year+2000,s);
Serial.print(s);
```
* Date is displayed in format: ` DD-MM-YYYY `  

***
---
Next we print time. rtc1307_getTime() reads current time from RTC.
```
Serial.constPrint(", Time = ");

rtc1307_getTime(&hour,&minute,&second);

itoa(hour,s);
Serial.print(s);
Serial.write(':');

itoa(minute,s);
Serial.print(s);
Serial.write(':');

itoa(second,s);
Serial.println(s);
```
*  Time is displayed in format: ` HH:MM:SS ` 
---
Finally code ends with END() macro.
```
}
END();
}
```

---
### 4.1.4 Makefile Content: 

---
```
#for AVR mega series 
PROJECT = rtc1307
MOREY_OS_PATH = ../../..

ARCH = AVR_MEGA
CONTROLLER = MEGA8

include $(MOREY_OS_PATH)/Makefile.include
```
```
#for Arduino_UNO Dev Board
PROJECT = rtc1307
MOREY_OS_PATH = ../../..

BOARD= ARDUINO_UNO

include $(MOREY_OS_PATH)/Makefile.include
```

**PROJECT** Macro will hold name of the **Project File Name**. MOREY_OS_PATH holds the location of Morey_os root directory. BOARD Macro should hold ARDUINO_UNO since we are programming for Arduino_uno board. And last line should remain the same as mentioned above.


---
### 4.1.5 Config.h File Content:  

This file declares Macros which are visible only inside the Morey_os. In every config.h, we have to mention following lines:  

          #ifndef CONFIG_H
          #define CONFIG_H
          

          #endif


RTC using Software pins of I2C:  
```
#ifndef CONFIG_H
#define CONFIG_H

#define COMPILER AVR_GCC
#define SERIAL_ENABLE
#define I2C_SOFT_ENABLE
// defined software pins C3->A3 and C2->A2
#define I2C_SOFT_SCL_PIN C3
#define I2C_SOFT_SDA_PIN C2

#endif

```
RTC using Hardware pins:  

```
#ifndef CONFIG_H
#define CONFIG_H

#define COMPILER AVR_GCC
#define SERIAL_ENABLE

#endif
```
---

***

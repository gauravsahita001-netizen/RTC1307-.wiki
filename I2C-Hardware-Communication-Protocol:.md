# 1. Introduction to I2C Protocol:  
First, Understand Why this is different from SPI and UART.
* I2C is a flexible communication protocol combining features of SPI and UART.
* Supports multiple slave devices connected to a single master (similar to SPI).
* Allows multiple masters on the same bus (unlike typical SPI setups).
* Multiple microcontrollers can communicate with one or more slave devices.
* Useful for sharing resources like memory (data logging) between controllers.
* Enables multiple controllers to drive a single display (e.g., LCD).
* Reduces wiring complexity compared to other communication protocols.  

I2C Uses two wires to Send and Recieve Data:  
<img width="1062" height="532" alt="image" src="https://github.com/user-attachments/assets/afbc7966-eeca-4f44-a902-00c176afcfd1"   />
<p><em> Figure: I2C Communication protocol</em>
</p>  

## 1.1 I2C Message Frames:  


<img width="1280" height="323" alt="image" src="https://github.com/user-attachments/assets/cb6e07f8-897e-437b-8aa7-396eab1497e0" />

With I2C, data is transferred in messages. Messages are broken up into frames of data. Each message has an address frame that contains the binary address of the slave, and one or more data frames that contain the data being transmitted. The message also includes start and stop conditions, read/write bits, and ACK/NACK bits between each data frame:

<img width="1280" height="514" alt="image" src="https://github.com/user-attachments/assets/00412b6b-1e34-4914-8402-8b1568c041bc" />

* Start Condition: SDA transitions from HIGH to LOW while SCL is HIGH
* Stop Condition: SDA transitions from LOW to HIGH while SCL is HIGH
* Address Frame:
     1. 7-bit or 10-bit unique address of the slave device
     2. Used by the master to select a specific slave
* Read/Write Bit:  
     a. 1 bit following the address  
     b. 0 → Master writes data to slave  
     c. 1 → Master reads data from slave  
* ACK/NACK Bit:  
Sent after every byte (address or data)  
**ACK (0)**: Data received successfully  
**NACK (1)**: Data not received / end of communication  

## 1.2 How does this protocol works?  
### 1.2.1 Addressing:  
I2C does not have a slave select lines like SPI, so it needs another way. So, it sends the address of the Slave before the data bits. If it matches the Slave's Address, then it sends data to the targeted Slave.  
In case of multiple slave, it compares the address, then the slave sends ACK bit- 0 back to Master. If the address doesn't match, the slave does nothing and the SDA line remains high.  
###  1.2.2 Read/Write Bit:  
The las0t bit of the address frame indicates the data direction.  
* 0 (LOW) → Master writes data to the slave  
* 1 (HIGH) → Master reads data from the slave  
###  1.2.3 The Data Frames:  
* After receiving the ACK from the slave, the master starts sending data.  
* Data Frame:  
Always 8 bits long.    
Sent MSB (Most Significant Bit) first.    
* ACK/NACK after Data:    
Each data byte is followed by an ACK/NACK bit.   
ACK (0): Data received successfully.  
NACK (1): Error or end of transfer.  
Sender waits for ACK before sending the next byte.  
* End of Transmission (Stop Condition):
Master sends a STOP condition after all data is transmitted.  
SDA goes from LOW to HIGH while SCL is HIGH.   
This signals the end of communication.  
# Connecting Single Master with Multiple Slaves:  
<img width="447" height="560" alt="image" src="https://github.com/user-attachments/assets/253c0c79-24c6-440d-9897-5ece94a8a22d" /> 
<p> 

* I2C uses addressing, allowing one master to control multiple slave devices.  
* 7-bit addressing:  
    Provides up to 128 unique addresses (2⁷).  
    Most commonly used in practice.  
* 10-bit addressing:  
    Provides up to 1024 unique addresses (2¹⁰).  
    Rarely used.  
* Multiple Slave Connection:  
    All devices share the same SDA (data) and SCL (clock) lines.  
    Each slave is identified by its unique address.  
* Pull-up Resistors:  
    SDA and SCL lines require pull-up resistors (typically 4.7 kΩ).  
    Connected to Vcc to ensure proper signal levels.  
 * Wiring Concept:  
    Devices are connected in parallel on the same bus lines.  
    Enables simple and efficient communication with multiple devices.  
</p>

# 2. I2C Communication Example (Arduino Uno Master-Slave):  
## 2.1 Connection:  

<img width="1024" height="419" alt="image" src="https://github.com/user-attachments/assets/50145a63-d363-4fb8-b1ad-5e1ad03d7936" />

## 2.2 Hardware Setup:  
* Device Used:  
   1 x Arduino Uno (Master)  
   1 x Arduino Uno (Slave)  
* Connection:  
* SDA (A4) → SDA (A4)  
* SCL (A5) → SCL (A5)  
* GND → GND (common ground)  
* Add 4.7/2.2 kΩ pull-up resistors from SDA and SCL to Vcc  
## 2.3 Working Principle:  
* The master sends the message "hello" to the slave.  
* After sending, the master requests data from the slave.  
* The slave receives the message and prints it on the serial monitor.  
* The slave then responds with the message "bye".  
* The master receives this response and displays it.  

This communication happens repeatedly at regular intervals.  
## 2.4 Master Operation:  
* Initializes I2C at 100 kHz clock speed.  
* Sends "hello" to slave address `0x10`.  
* Requests 4 bytes of data from the slave.  
* Displays:  
     `success` if communication is successful  
      `Received data from the slave`  
## 2.5 Slave Operation:  
* Configured with I2C address `0x10`.    
* Waits for data from the master.    
* When data is received:  
      Reads and prints the message.  
* When the master requests data:  
      Send `bye` back to the master.  

# 3 I2C Master-Slave Library:   
To include I2C Master-Slave header file in your code, you need to add following lines in your code:   
```
#include "I2cMaster.h"  
```
```  
#include "I2cSlave.h"  
```
```
#include "lib/debug.h"  
```  
You can also find sources for I2C Master and Slave Library here:    
[Master Library](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/blob/main/os/drivers/I2cMaster.h)   
[Slave Library](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/blob/main/os/drivers/I2cSlave.h)   
## 3.1 I2C Master and I2C Slave:  
First step to initialise the Master and Slave, which holds the essential data required by I2c Master and I2C Slave respectively lib function.Initialisation is done as follows:   
```
I2cMaster.begin(10000);  
```
```
I2cSlave.begin(0x10); // here, 0x10 is a slave address    
```
### 3.1.1 I2C Master Transfer Function:  
`I2cMaster.transfer(mos_uint8_t slave_address, void * data_tx_void, mos_uint16_t data_tx_len, / void * data_rx_void, mos_uint16_t data_rx_len)`   
Above Function transfer and Receive data.  
```
I2cMaster.transfer(0x10,"hello",6,temp,4);  
```
where,  
0x10-> Slave Address  
"hello"-> Sends data to Slave  
6-> Length of the data received by Slave   
temp-> Receiving Data from Slave   
4-> Length of data rx by master  

### 3.1.2 I2C Slave Function:  
* `I2cSlave.rxComplete(void)`  
This function checks the receving status of Slave.
```
I2cSlave.rxComplete()  
```
---
* I2cSlave.read(void * data_rx_void, mos_uint16_t * data_rx_len):  
Reads received data from master.
```
I2cSlave.read(data, &len);  
```  
---  
* I2cSlave.txComplete(mos_uint16_t * data_tx_len):  

Checks if Data transmission to master is complete.  
```
I2cSlave.txComplete(&len)  
```   
---
* I2cSlave.read(void * data_tx_void, mos_uint16_t data_tx_len):  
Send data to the master.   
```
I2cSlave.read(data, &len);  
```
Note: Call this only after rxComplete() is true.  

---  
# 4. Code for I2C Master-Slave Callback test:  

Master Code:  
```c
// Declare here all header files used in the code.h , OS related files are included by default
#include "morey_os.h"
#include "I2cMaster.h"
#include "serial.h"

// Declare all initialization functions of controller peripherals in the setup function below
void setup(void)
{    
	Serial.begin(9600, SERIAL_8N1);
	I2cMaster.begin(100000);
}

// Delcare all processes here
TASK_CREATE(master_tx,"master transmit");

// Delcare autostart  processes here. Atleast one process must be autostarted;
TASK_AUTOSTART(&master_tx);

TASK_RUN(master_tx)
{
  // Declare all variables here, please read documentation to understand 
  // which variables should be declared as static variables 
char temp[10];  

  // Process starts here  
  BEGIN();  
	Serial.constPrintln("Master : ");

  while(1)
  {
	Serial.constPrintln("sending data");
	if(I2cMaster.transfer(0x10,"hello",6,temp,4)==0)
	{
		Serial.constPrintln("success");
		Serial.constPrint("Data received = ");
		Serial.println(temp);
	}
	else
		Serial.constPrintln("failed");
	DELAY_SEC(10);
  }
  
  // process ends here
  END();
}

```
Slave Code:  
```c
// Declare here all header files used in the code.h , OS related files are included by default
#include "morey_os.h"
#include "I2cSlave.h"
#include "serial.h"

// Declare all initialization functions of controller peripherals in the setup function below
void setup(void)
{
	Serial.begin(9600);
	I2cSlave.begin(0x10);
}

// Delcare all processes here
TASK_CREATE(i2c_slave,"i2c slave");

// Delcare autostart  processes here. Atleast one process must be autostarted;
TASK_AUTOSTART(&i2c_slave);

TASK_RUN(i2c_slave)
{
	// Declare all variables here, please read documentation to understand 
	// which variables should be declared as static variables            
	char data[50];
	mos_uint16_t len;
	
	
	// Process starts here  
	BEGIN();
	Serial.println("Slave : ");
	I2cSlave.print("bye",4);

	while(1)
	{		
		if(I2cSlave.rxComplete())
		{
			I2cSlave.read(data,&len);
			Serial.constPrint("Data = ");
			Serial.println(data);
		}
		
		if(I2cSlave.txComplete(&len))
		{
			Serial.constPrintln("Data sent!");
			I2cSlave.print("bye",4);
		}		
		DELAY_SEC(0.1);
	}
	  
  // process ends here
  END();
}  
```
## 4.1 Master Code Explaination:  
 
### 4.1.1 Header Files:  
```c
#include "morey_os.h"
#include "I2cMaster.h"
#include "serial.h"   
```  
### 4.1.2 Setup Function:  
```c
void setup(void)
{    
	Serial.begin(9600, SERIAL_8N1);
	I2cMaster.begin(100000);
}  
``` 
SERIAL_8N1: 8 data bits, no parity, 1 stop bit  
### 4.1.3 Task Creation (RTOS Part)  
```c
TASK_CREATE(master_tx,"master transmit");
TASK_AUTOSTART(&master_tx);   
```
Here, we creat a task named `master_tx`.  
AUTOSTART automatically starts the task when system boots. If number of tasks are more than one atleast one process must be autostarted.  

### 4.1.4 TASK_RUN(master_tx):  
This task contains the main logic of the program.  

```c
TASK_RUN(master_tx)
{
  char temp[10];  
  BEGIN();  
    Serial.constPrintln("Master : ");

  while(1)
  {
    Serial.constPrintln("sending data");
    if(I2cMaster.transfer(0x10,"hello",6,temp,4)==0)
    {
        Serial.constPrintln("success");
        Serial.constPrint("Data received = ");
        Serial.println(temp);
    }
    else
        Serial.constPrintln("failed");
    DELAY_SEC(10);
  }
  END();
}
```  
Step-by-Step:
  
* 1. Variable declaration:  
char temp[10]; → Buffer to hold data received from the slave.  

---

* 2. Task start
BEGIN(); → Marks the start of the process (OS macro).  

---

* 3. Initial print
Prints "Master :" once when the task begins.  

---

* 4. Infinite loop
Continuously tries to send and receive data.  

---

* 5. I²C transfer

⋅⋅⋅⋅* I2cMaster.transfer(0x10,"hello",6,temp,4)
Sends "hello" (6 bytes including null terminator) to slave at address 0x10.  
Attempts to read 4 bytes back into temp.  
Returns 0 if successful.  
 
---

* 6. Result handling:  
If success → prints "success" and the received data.  
If failure → prints "failed". 

---

* 7. Delay:  
DELAY_SEC(10); → Waits 10 seconds before repeating.  

---

* 8. Task end:  
END(); → Marks the end of the process (OS macro). 

--- 

## 4.2 Slave Code Explaination:  
### 4.2.1 Header:  
```c
#include "morey_os.h"  
#include "I2cSlave.h"  
#include "serial.h"  
```
### 4.2.2 Setup Function:  
```c
void setup(void)
{
    Serial.begin(9600);
    I2cSlave.begin(0x10); // initialize slave with address 0x10
}
```
### 4.2.3 Task Declaration:  
```c
TASK_CREATE(i2c_slave,"i2c slave");
TASK_AUTOSTART(&i2c_slave);
```   
Defines a task called `i2c_slave`.  
Sets it to autostart, so it begins running when the OS starts.  
### 4.2.4 TASK_RUN:  
```c
TASK_RUN(i2c_slave)
{
    char data[50];
    mos_uint16_t len;

    BEGIN();
    Serial.println("Slave : ");
    I2cSlave.print("bye",4);

    while(1)
    {       
        if(I2cSlave.rxComplete())
        {
            I2cSlave.read(data,&len);
            Serial.constPrint("Data = ");
            Serial.println(data);
        }
        
        if(I2cSlave.txComplete(&len))
        {
            Serial.constPrintln("Data sent!");
            I2cSlave.print("bye",4);
        }       
        DELAY_SEC(0.1);
    }
    END();
}
```  
Step-by-step:  

* 1. Variable declaration:  
a. char data[50]; → Buffer for incoming data.    
b. mos_uint16_t len; → Stores length of received/transmitted data.  
  
---

* 2. Task start:  
a. BEGIN(); → Marks the start of the process.  
b. Prints "Slave :" once.  
c. Immediately queues "bye" (4 bytes) to be sent to the master.    

---

* 3. Main loop:  
Runs continuously.  

--- 

* 4. Receive handling:  
a. if(I2cSlave.rxComplete()) → Checks if new data arrived from the master.  
b. I2cSlave.read(data,&len); → Reads the data into data buffer.  
c. Prints "Data = " followed by the received string.  

---

* 5. Transmit handling:  
a. if(I2cSlave.txComplete(&len)) → Checks if the last transmission finished.  
b. Prints "Data sent!".  
c. Queues "bye" again for the next transmission.  

---

* 6. Delay:  
DELAY_SEC(0.1); → Small pause (100 ms) to avoid busy looping.  

---

* 7. Task end:  
END(); → Marks the end of the process.

## 4.3 Config File content:  
```c
#ifndef CONFIG_H
#define CONFIG_H

#define COMPILER AVR_GCC
#define SERIAL_ENABLE
#define I2C_SLAVE_ENABLE
#define DEBUG_LEVEL_CONF DEBUG_TEXT_ONLY

#endif  
```  
## 4.4 MakeFile Content:  
For Master Code:  
```c
PROJECT = i2c_master
MOREY_OS_PATH = ../../..

#ARCH = AVR_MEGA
#CONTROLLER = MEGA8

BOARD = ARDUINO_UNO

include $(MOREY_OS_PATH)/Makefile.include  
``` 
For Slave Code:  
```c
PROJECT = i2c_slave 
MOREY_OS_PATH = ../../..

#ARCH = AVR_MEGA
#CONTROLLER = MEGA8

BOARD = ARDUINO_UNO

include $(MOREY_OS_PATH)/Makefile.include
```
PROJECT Macro will hold name of the project file name. MOREY_OS_PATH holds the location of Morey_os root directory. BOARD Macro should hold ARDUINO_UNO since we are programming for Arduino_uno board. And last line should remain the same as mentioned above.  


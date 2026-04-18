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





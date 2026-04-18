# Introduction to I2C Protocol:  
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

# I2C Message Frames:  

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

# How does this protocol works?  
## Addressing:  
I2C does not have a slave select lines like SPI, so it needs another way. So, it sends the address of the Slave before the data bits. If it matches the Slave's Address, then it sends data to the targeted Slave.  
In case of multiple slave, it compares the address, then the slave sends ACK bit- 0 back to Master. If the address doesn't match, the slave does nothing and the SDA line remains high.  
## Read/Write Bit:  
The last bit of the address frame indicates the data direction.  
* 0 (LOW) → Master writes data to the slave  
* 1 (HIGH) → Master reads data from the slave  
## The Data Frames:  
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






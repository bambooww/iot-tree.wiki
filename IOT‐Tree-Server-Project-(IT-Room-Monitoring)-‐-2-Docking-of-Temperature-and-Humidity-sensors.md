​
This article is the third in a series of project articles. If you are not familiar with the previous content, please refer to



The original plan for this chapter was to explain the docking of air conditioning equipment, but it was later discovered that it was necessary to first clarify the content of RS485 and Modbus protocols, otherwise we would not be able to meet this hands-on requirement. Therefore, this article focuses on the simplest device, temperature and humidity.

# 0 on-site docking preparation

Our on-site implementation adopts the following approach: first, ensure that the power supply of the monitoring box is normal, and then connect the Ethernet interface of the serial server to the internal network switch. Then our laptops can also be connected to the intranet and on the same network segment as the serial server of the monitoring box.

Configure relevant software on the computer to ensure that the monitoring box can be accessed normally with the software on the PC.

Below, based on my experience and understanding, I will give you a simple and intuitive explanation of the RS485 interface and the Modbus RTU protocol based on it. If you are already familiar with this, you can skip it. If you don't understand, then these contents should be the easiest textbooks for you to comprehend.

​## 0.1 RS485 interface

The RS485 interface can be said to be the most commonly used and simplest electrical interface on industrial equipment sites. Just two wires are needed to connect multiple RS485 devices together, and the connection between devices is done in a "hand in hand" manner. Below, I will give you a simple schematic diagram:

<img width="670" height="186" alt="image" src="https://github.com/user-attachments/assets/b98b4ac8-0417-4b23-9fec-ccf4a8d6bdc4" />

The four devices in the above picture all have RS485 interfaces, and we can connect them hand in hand with 2-core cables. This diagram is almost identical to the actual on-site wiring and is not an abstract schematic diagram. In fact, it is best to use a two core shielded cable for the cable above, which can connect the shielding layer of the cable to the ground. If some industrial sites have stricter requirements, you must purchase RS485 special cables for this two core cable. I feel that the difference inside is that, in addition to the shielding layer, the two cores inside are wound together, which can have better anti-interference ability. If the distance between the devices above is too far, a 120 ohm resistor may need to be connected at both ends of the entire cable to avoid signal reflection.

In fact, the computer room environment is very good and the distance is close. Basically, you can easily find any two core wire to handle it.

So why is RS485 interface so popular?

It is obvious that this connection has become so simple that it cannot be any simpler, and theoretically the distance can reach 1000 meters, which can meet the connection needs of most industrial field equipment. Meanwhile, they also have inherent advantages in anti-interference ability, so how do these two cores resist interference?

RS485 uses voltage difference method to transmit data between cores A and B. When the voltage difference exceeds a certain value, it is considered as 1, and below a certain value, it is considered as 0. You can imagine that there was a sudden lightning strike near the four devices above, causing interference voltage to be induced on the cable by electromagnetic waves. This interference voltage can be considered similar on the two cores, so the voltage difference on the cable is almost unaffected (this should be the ability to resist common mode interference, don't be fooled by this professional term, it should be as simple as that in plain language).

Take a closer look at the four devices above, which are connected together by three cables, forming a bus overall. By tapping your toes, you can understand that only one of the four devices can send data at the same time - the sending device controls the voltage difference between the 485A and 485B cores, while the other devices observe this change to obtain corresponding data. Moreover, consistency between devices is required for normal communication.

### 0.1.1 Speaking speed: baud rate
Devices on the same bus must follow the same signal change speed, that is, the time interval between the 0-1 changes of lines AB must be consistent, otherwise it will be chaotic. For example, 2400, 4800, 9600, and 19200 represent the number of changes per second, and the higher the baud rate, the greater the amount of data that can be transmitted per second (transmission rate). But it is obvious that the higher the speed, the lower the anti-interference ability. The baud rate I use the most on industrial sites is 9600

### 0.1.2 Data Byte Bit Count and Verification
Our computer's data is basically based on bytes, and RS485 AB can only transmit 1 bit of differential pressure at a time. Therefore, in order to transmit bytes, in addition to consistent baud rates, it is also necessary to set the number of bits for each data, such as 8, stop bit 1, and whether to send parity check. These parameters only need to be consistent across all devices on a bus.

With the unified parameters of RS485 above, devices can now communicate with each other. Not enough: For example, if you speak Chinese and another person on the bus speaks English, and they can't understand each other, then it's impossible to transmit information. There is also a problem: if there are two devices sending data on this bus at the same time, it will be a chaotic fight. So how can we avoid it? This requires a coordination mechanism between devices, which is a communication protocol.

## 0.2 Modbus RTU protocol
With the RS485 bus and four devices above, it's like having four people, each with a mouth and ears. But these people are all quite foolish, only one person can speak at a time, and only others can understand. At this point, we need to make them follow some speaking rules, which is the communication protocol. For communication, Modbus RTU protocol is one of the simplest communication protocols in industrial fields.

### 0.2.1 Division of master-slave devices
The Modbus protocol stipulates that there can only be one master device on a bus, and all others are slave devices. All communication can only be initiated by the master device, and the slave device determines whether it needs to answer based on the initiated request. After the master device's request ends, a corresponding slave device starts sending its own response data.

This master-slave mechanism ensures that only one device sends data on the bus at the same time.

This master-slave device limitation can meet the needs of most industrial sites. Taking our data center monitoring as an example, the monitoring box we made can provide 3 RS485 interfaces and establish 3 RS485 buses. The RS485 port of the monitoring box is the master device, while the machines and sensors on site are slave devices. After connection, if our monitoring box does not initiate a request, they will not send any information.

### 0.2.2 From device address
Taking the four devices in the above figure as an example, if "Device 1" is the primary device, how should it be distinguished from the secondary devices (Device 2, Device 3, Device x). The Modbus protocol stipulates that each slave device can have a 1-byte device address (value range 1-254). The addresses of the slave devices on the same bus cannot be the same. This way, when the master device initiates a request, the first byte is the slave device address. After discovering the request data from the master device, all slave devices on the bus only need to determine the first byte to know if it is the content they should reply to. And when responding, the first byte of the data sent is also its own address.

### 0.2.3 Function code
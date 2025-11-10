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
​
With the above content, we can now enter the detailed transmission data of a "request response" from the master device to one of the slave devices.

According to Modbus regulations, the first byte of a request initiated by a master device is the device address, and the second byte is the function code, which represents the type of request. The most commonly used data reading function code is:

* 01 Read coil status

Obtain the current state (ON/OFF) of a set of logic coils.In human terms, it is actually reading read-only switch values or boolean values, with 1 bit per data.

Address format: 000xx

* 02 Read input status

Obtain the current state (ON/OFF) of a set of switch inputs. In human terms, it is actually a read-write switch or boolean value, with 1 bit per data

Address format: 100xx

* 03 Read and hold register

Retrieve the current binary value from one or more hold registers. In human terms, it is actually reading, reading, and writing Word data, with each data being 16 bits (Word)

Address format: 400xx

04 Read input register

Retrieve the current binary value from one or more input registers. In human terms, it is actually reading read-only Word data, with each data being 16 bits (Word)

Address format: 300xx

If the master device wants to write data to a slave device, these two function codes are the most commonly used

05 Set single coil

Forcefully set the on/off state of a logic coil. In human terms, it is actually writing a single read-write switch or boolean value, with 1 bit of data

Address format: 100xx

06 Pre set single register

Load the specific binary value into a hold register. Speaking of human language: It is actually writing a single readable and writable Word data, with 16 bits of data (Word)

Address format: 400xx

The naming of the function code above is very strange. I feel that it is a legacy of the era when relays were used in history, so I have added my personal language explanation to you. In addition, in software configuration, you don't need to know these specific function codes. You just need to follow the corresponding address format, and the software itself knows which function code should be used.

If you have first encountered it, you may nod a lot. It's okay, we will gradually explain the specific equipment later. You just need to know the following: each device has a data block inside, multiple data inside, and each data has its own address. These data will constantly change as the device operates. Our master device can directly obtain response data from these devices through function codes and address parameters, or write data to the slave device by writing function codes and addresses - to achieve the effect of controlling the device.

If this is your first time encountering these contents and you are not confused, congratulations. The seemingly complex equipment and intimidating circuits, as well as the internal operating mechanisms of industrial sites, are about to be seen through by you. The mystery that attracts you is about to be unveiled.

# 1 Installation of monitoring box and preparation for software docking

We will install the monitoring box on site and connect it to 220VAC power supply, so that the box can provide us with 12V and 24V DC power. This also provides convenience for our on-site equipment installation and debugging.

After each device is installed on the guide rail on site, I usually conduct separate testing or parameter settings for it. You can see that most of our devices have RS485 interfaces, and different addresses must be assigned on the bus. Due to different manufacturers, each device has its own unique address setting method. This requires the manufacturer to provide a sufficiently detailed manual.

To debug the device, it is recommended that you install ModScan software. This software directly supports the Modbus protocol and is relatively compact, allowing it to simulate the main device on a computer. To use this software, you need to have a good understanding of the Modbus protocol, while also considering device limitations - some devices with weaker computing power do not allow reading too much data at once, and you also need some skills when using ModScan for testing. I only need to configure the relevant address to use the open-source project software IOT Tree. Moreover, this software is also used to configure and monitor the UI in the project, so this article will use this software as a testing and deployment tool to advance the entire process.

## 1.1 Installation and brief introduction of IOT-Tree software
You can search for IOT-Tree on GitHub, enter the project interface, and download the latest version from the release. This software only needs to be decompressed to run.

[download IOT-Tree Server](https://github.com/bambooww/iot-tree/releases)

After the installation and startup of this software, the documentation inside is quite comprehensive. It is recommended to take a quick look at it when you have time, and I will not go into detail here.

Assuming that you have already installed and started this software on your laptop, open a browser to access the local management address http://localhost:9090/admin/ Enter the main interface of system management, click the "+Add" button above the "Local Projects" area, fill in your project name and title, and create a new project.
​
<img width="723" height="524" alt="image" src="https://github.com/user-attachments/assets/46120e11-5ea8-46ff-adb3-995b0e88b7c3" />

Then click on the newly created project to enter the project management main page. As shown in the figure below:

<img width="680" height="225" alt="image" src="https://github.com/user-attachments/assets/65df49fd-0a47-4129-8996-90934a7ebd64" />

The biggest feature of IOT-Tree is the separation of device access and data organization. You can first test the device using RS485 direct connection, configure it, and then switch the access in the actual project environment. The data organization does not need to be modified.  

# 2. Directly test temperature and humidity module based on RS485 interface

## 2.1 Test Circuit

I am using a USB-RS232-RS485 adapter cable as shown in the following figure:

<img width="678" height="223" alt="image" src="https://github.com/user-attachments/assets/4426ddc4-9a00-4103-8e28-5e73333332d0" />

After inserting the USB port into the computer, right-click on my computer, select "Manage", click on "Device Management" in the pop-up computer management window, and then expand "Ports (COM and LPT)" in the "Device List" on the right. You will see the following content:

<img width="331" height="73" alt="image" src="https://github.com/user-attachments/assets/dfadca26-a333-4a8d-a345-7fc749caff85" />

Please remember this COMX (mine is COM3), which is the port identifier for the serial port under the Windows system. Through our adapter cable, it represents the corresponding RS485 interface.

Now please prepare the temperature and humidity sensor, connect a two core cable from the monitoring box to the 12V power supply, and connect the positive and negative poles of the sensor's power supply. Then use a two core cable to connect the USB-RS485 adapter to the temperature and humidity sensor. As shown in the figure below

<img width="684" height="320" alt="image" src="https://github.com/user-attachments/assets/20645d33-a3d2-4bc4-86bc-8d6593933fb0" />



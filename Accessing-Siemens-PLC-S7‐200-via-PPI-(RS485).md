It is assumed that you are already familiar with Siemens PLC S7-200 (of course, it would be better if you have worked on some projects using this PLC).

# 1 Device and environment preparation
## 1.1 Method for interfacing with PLC
The PLC model I am using is S7-200 CPU 224XP CN, which features two RS485 interfaces (corresponding to two 9-pin interfaces 3 and 8).

<img width="500" height="257" alt="image" src="https://github.com/user-attachments/assets/688c3979-9f0a-49e8-aff1-c59fdab9b7f2" />

The definition of the 9-pin interface of S7-200 is shown in the figure below:

<img width="448" height="238" alt="image" src="https://github.com/user-attachments/assets/be60d347-41c7-4ed6-b0c0-7a2992492460" />

You only need to use a two-core shielded cable, connect the 8-pin A and 3-pin B, and connect the shielding layer to the shielding shell of the 9-pin connector (my personal experience is that if the distance is short and there are no interference sources on site, a regular two-core cable will not cause any problems).

Now that you have an RS485 interface, you can connect it in the following ways

1) If the device running the IOT-Tree Server has an RS485 interface directly, you can just connect it.

2) If you are running IOT-Tree Server on a PC, you can use the PC's serial port to RS485 converter or USB-RS485 converter for connection.

Both of the above will use serial port docking in the system.

3) You can use a serial server module supporting RS485 interface for docking, and then convert it to Ethernet, using TCP for docking.

This example uses the second method

## 1.2 PLC preparation
When programming the PLC locally through STEP 7 MicroWIN, if the program utilizes its own protocol and occupies one of the interfaces, do not use that interface for connection. The rest is up to you to handle.

If the S7-200 RS485 port is not occupied, it directly supports the PPI protocol. The PLC address is 2

Power on the PLC and download the program to start.

## 1.3 Installation and configuration of PC-side IOT-Tree Server
This example demonstrates the installation and deployment of IOT-Tree Server on a standard PC Windows environment. If you haven't installed IOT-Tree Server yet, you can refer to:

[quick start](https://github.com/bambooww/iot-tree/blob/main/web/doc/cn/doc/quick_start.md)

Of course, IOT-Tree can also run on ARM Linux devices. The device I am using is shown below

<img width="273" height="518" alt="image" src="https://github.com/user-attachments/assets/1f6d4a84-542a-4a8a-9421-b9992a614adc" />

The PC connects to the RS485 interface using the USB-RS485 method, and the corresponding serial port within the PC operating system is COM3.

After all the above preparations are completed, we can proceed to connect using the IOT-Tree via the PPI protocol.

# 2. IOT-Tree configuration process
I have already established an automated monitoring project locally, and have integrated some RS485 Modbus RTU devices. If you are starting a new project, the existing content in the project will not affect subsequent configurations.

Click to enter the project configuration page. My project content is as follows:

<img width="676" height="187" alt="image" src="https://github.com/user-attachments/assets/814eda56-dd59-4c3f-babf-52e4a30ea31f" />

## 2.1 Addition of COM Connector and Channel
Click on "Connectors" in the top left corner, select "COM" from the menu, and then fill in the following content in the pop-up window:

<img width="677" height="338" alt="image" src="https://github.com/user-attachments/assets/97029777-e249-4fbb-892f-cd63c6537ecb" />

Click the "Ok" button, and you will see a new COM port added on the left.

Next, we right-click on the project root node and select "New Channel". In the pop-up dialog, fill in the following content:

<img width="683" height="301" alt="image" src="https://github.com/user-attachments/assets/d69e6266-b755-4df4-a976-bef89cdc7c35" />

Among them, click to select "Siemens S7-200" or "Siemens PPI" as the driver. This driver corresponds to the PPI protocol. Click OK to complete the addition of the channel.

Next, click and hold the small square on the right side of the connector "s7_2" with the mouse, drag the line segment to the position above the small square on the left side of the channel "s7ch", and then release. The system will establish the association between the connector and the channel, as shown in the following figure:

<img width="533" height="161" alt="image" src="https://github.com/user-attachments/assets/cdcab934-5109-401a-8082-a4cf71e2509c" />

From this, we can see that if the left side adopts the serial-to-Ethernet conversion method for access, only different accesses are required, without affecting the channel-related configurations (the separation of access and data organization enables IOT-Tree to handle various device and data accesses more elegantly).

## 2.2 Add PLC device node
Right-click on the "s7ch" node in the channel, select "New Device", and fill in the device information in the pop-up dialog:
```
Name=plc2
```
No other information is required. After clicking OK, the corresponding device node will appear below the channel. Click on this node, then click the Properties tab in the main content area on the right, and modify the value in the Device Address property to 2. Finally, click the Apply button in the top right corner to save the changes. That is shown below:

<img width="680" height="281" alt="image" src="https://github.com/user-attachments/assets/c4811fef-23cb-4b51-82c1-88f80a86e27f" />

## 2.3 Add device data items (Tags)

The internal data of S7-200 is managed through different storage areas, such as output mapping register area Q, input mapping register I, variable storage area V, and so on. The PPI driver corresponding to IOT-Tree Server is also compatible with this PLC data addressing method.

Click the [Tags] tag in the main content area, and the content below will be the tags list page corresponding to the plc2 device. We can click the +Add Tag button above to add.

In the pop-up dialog, we fill in the following content:

```
Name=q0_1
Title=Q0.1
Date type=bool
R/W=Read/Write
Address=Q0.1
```
<img width="695" height="320" alt="image" src="https://github.com/user-attachments/assets/7a7b1b58-2e63-43d3-8c09-94ce3ba8f3eb" />

After clicking OK, you will see this new tagadded to the list. Using the same method, we have added the following content:
```
Name=qb
Title=QB
Date type=uint8
R/W=Read/Write
Address=QB0

Name=t40
Title=T40
Date type=uint32
R/W=Read Only
Address=T40

Name=i1_0
Title=I1.0
Date type=bool
R/W=Read Only
Address=I1.0

Name=vb100
Title=VB100
Date type=uint8
R/W=Read/Write
Address=vb100
```

Finally, we completed the following list of data tags under the device plc2:

<img width="688" height="190" alt="image" src="https://github.com/user-attachments/assets/68a538b6-0c6f-40c4-a479-94895b0bced9" />

The key content is the Address content of each Tag, which is compatible with Siemens' PLC programming software. Another corresponding item is the Value type, indicating that the input Address may limit the Value type. When writing, you can click the "Check Address" button on the right side of Address, and it will automatically help you make modifications.

The tags we configured will be used in the IOT-Tree Server project. Obviously, if you want the upper system and the internal program of the PLC to coordinate and cooperate for control, you can simply define some common variables as tags for mutual writing and reading.

Next, we can run it to see the effect.

# 3 Running effect

Ensure that the PLC is powered on and running, and that COM3 is not occupied. Then, click the green "Start Project" button located above the project configuration.

<img width="687" height="169" alt="image" src="https://github.com/user-attachments/assets/00657465-da58-4c3b-8b83-1d9a8bb46e1e" />

# 4. Going one step further

In this project, you can add a Human-Machine Interface (HMI) node and design the operation UI through online editing. For this part, please refer to the IOT-Tree documents. For example, in my project, I have implemented the following monitoring UI:

<img width="686" height="295" alt="image" src="https://github.com/user-attachments/assets/07b9bb2c-4a97-4017-84c2-c647a2f97252" />

Alternatively, you can also export the organizational nodes in the project directly in the HTTP JSON format, facilitating the access of real-time data by other systems. For instance, if you right-click on the plc2 node and select "Access", you can view the exported JSON data in the pop-up window, which is highly convenient for other systems to access:

<img width="663" height="412" alt="image" src="https://github.com/user-attachments/assets/f6c9e442-f780-4d90-8e19-83c4ce506324" />

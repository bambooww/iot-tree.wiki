<img width="595" height="444" alt="image" src="https://github.com/user-attachments/assets/8042de3c-b5bf-41df-8c46-1ad97e2d4ed4" />

This article introduces the specific process of using IOT-Tree Server to connect Mitsubishi Q series PLC through MC protocol. This is also the basic process for me to use this software to connect a large machine and obtain data. This machine uses Mitsubishi PLC, CPU model Q03UDECPU, and a large number of expansion modules. The user requested to connect to this machine, regularly obtain relevant data and package it in JSON format to send to the cloud - the cloud provides MQTT borker, and I only need to push the data to the MQTT Borker task to complete it.

The whole process is easy except for configuring relevant data points, which takes some time.

This article uses simple examples to introduce the entire process clearly to you, hoping that you will benefit.

# 1. Device and environmental preparation
## 1.1 Preparation for PLC communication docking

The Mitsubishi Q03UDECPU PLC has an Ethernet interface that directly supports the Mitsubishi MC Ethernet communication protocol. But the PLC needs to set the IP address and open the MC protocol related ports for IOT-Tree access.

In the Mitsubishi PLC programming software GX Works project, double-click on "Parameters/PLC Parameters" and find the "Built in Ethernet Settings" page in the pop-up window. As shown in the figure below:

<img width="675" height="487" alt="image" src="https://github.com/user-attachments/assets/bf60bdfb-1dfa-47c9-b22b-5ae79a42c314" />

Then click the "Open Settings" button on the right side of the IP address settings area, and you will see an open port settings table. Select one row and set it as follows:

```
Protocol=TCP
Open=MC
Port=22222
```
<img width="675" height="428" alt="image" src="https://github.com/user-attachments/assets/b29a2c12-6188-420e-b50d-034be9c847ee" />

You can set other values for the port number. This represents the PLC using TCP 22222 port, which provides a communication interface for the MC protocol to the outside world. After writing the settings into the PLC, the preparation of the PLC is completed. Of course, you also need to record the IP address of the PLC (in this example, the address is 192.168.1.101).

## 1.2 IOT Tree Operating Environment Preparation

The device running IOT-Tree instance in my project is an embedded ARM Linux edge computing small module, which is as follows:

<img width="231" height="518" alt="image" src="https://github.com/user-attachments/assets/20fdb7a3-7193-4020-ba99-902cbd9744c7" />

There are the following parameters that can directly support the operation of IOT Tree:

|The overall size | 157 * 125 * 28mm|
|CPU |RK3506J, 3* Cortex-A7@1.2GHz|
|Memory| 512MB|
|Storage| 8GB|
|Serial port| 2 channels RS485|
|Ethernet| 2-channel 10/100Mbps|
|Power supply| 9V~36V wide voltage DC|
|Working temperature| -40 ℃~85 ℃|

On site installation only requires installation onto standard rails, coupled with a 24V DC power supply and network connection, to complete the hardware environment deployment. One network port of the edge device is connected to the user's local Ethernet network (IP address: 192.168.0.11) - supporting external Internet connection, and the other network port is connected to the PLC operating environment switch (IP address: 192.168.1.201). Two network ports are securely isolated using different network segments, which is very simple overall.

# 2 IOT-Tree access Mitsubishi PLC data configuration process

Accessing edge device management address http://192.168.0.11:9090 After entering the administrator user password, enter the main management page. In the local project block, add a new project title: "Mitsubishi Q-PLC docking". As shown in the figure below:

<img width="649" height="177" alt="image" src="https://github.com/user-attachments/assets/5d9596fa-5b5e-403c-94f2-702fc956d980" />

Click on this project to enter the project management main page, and then we can start the specific configuration process.

<img width="832" height="606" alt="image" src="https://github.com/user-attachments/assets/a482bdbf-c2ac-4236-9231-73fd7fea8293" />

## 2.1 Configuration Connector

Because the MC protocol is a TCP Server on the PLC side, the connector in the IOT-Tree project should use the TCP Client. Click on the Connector menu in the upper left corner, select "Tcp Client", and fill in the following information in the pop-up dialog, especially noting that the host and port are the IP address of the PLC and the previously set MC support port 22222. As follows:

<img width="1037" height="675" alt="image" src="https://github.com/user-attachments/assets/efa258aa-bb40-4fdd-9435-8ef834f4c89d" />

After clicking OK, the connector configuration is completed:

## 2.2 Configuring Channels and Devices

Next, we browse through the tree root nodes in the middle and right-click to select "Add Channel". Fill in the following information in the pop-up dialog, where the driver clicks and selects "Mitsubishi MC Ethernet TCP".

<img width="1003" height="586" alt="image" src="https://github.com/user-attachments/assets/6c8f6530-5ce3-4796-904c-f42270311179" />

After confirmation, the addition of channel nodes is completed. Then left click on the connection port of PLC1 to the top of the connection terminal of this channel, and release the left button to establish the association for connecting to this channel:

<img width="436" height="141" alt="image" src="https://github.com/user-attachments/assets/6545c824-952e-4742-a4ba-de16241aa3a0" />

Next, we will add PLC devices under this channel: right-click on the PLC1 channel and select "Add Device". Fill in the following information in the pop-up dialog:

<img width="1005" height="587" alt="image" src="https://github.com/user-attachments/assets/39e3b21c-73d8-4e69-967a-1fc08f8b6d37" />

After completion, we can see this device node below the channel

<img width="559" height="147" alt="image" src="https://github.com/user-attachments/assets/fa421e4f-c3b3-4fba-a244-184adf04215e" />

Next, you can add the data tags that need to be collected under this device node.

## 2.3 Configure collected data tags

Click to select the Q03ude node, and you can add the data to be collected in the tag list on the right.

Click the 'Add Tag' button to bring up the following tag editing window.

<img width="1057" height="667" alt="image" src="https://github.com/user-attachments/assets/d2f2a440-b64a-4c02-bc83-78ea5df148b8" />

```
The tag name must comply with the variable name specification; The address format filled in the address area is consistent with the specifications required by Mitsubishi PLC. If you are unsure whether the address and data type are reasonable, you can click the "Automatically check address button". IOT-Tree will determine the validity and standardize the format based on the current address content, and automatically set the data type. Of course, you can also click on Help to view the supported Mitsubishi PLC address formats and ranges.
```

If you don't have many data points to collect, you can simply configure all the tags(collection points) under the PLC device node. However, if there are many data points that need to be collected, it is recommended to add tag group sub nodes under this device node for classification, and then add tags under different groups. Please refer to other IOT-Tree articles, which will not be elaborated here. The final effect of configuring tags and tag groups is as follows:

<img width="995" height="362" alt="image" src="https://github.com/user-attachments/assets/b87b401b-0aa0-4536-996a-2582e0acf77b" />

​# 3 Uses message flow MQTT nodes to send data to the cloud

Please refer to the article for this section: [Pushing Data by IOT‐Tree message flow MQTT module nodes](https://github.com/bambooww/iot-tree/wiki/Pushing-Data-by-IOT%E2%80%90Tree-message-flow-MQTT-module-nodes)

This article provides a detailed explanation on how to use different strategies to send project data to the cloud through MQTT module nodes in IOT-Tree message flow, and receive cloud instructions for subsequent processing. And in this case, only the collected data needs to be packaged and pushed regularly, so we will not elaborate on it again.

​# 4 Other explanations

The device is running on site, and this project must automatically start after being powered on. You need to set this project to automatically start in the project list on the management main page:

<img width="738" height="108" alt="image" src="https://github.com/user-attachments/assets/a90143bf-f5b6-4709-a04e-301e712c9e82" />

​
<img width="597" height="427" alt="image" src="https://github.com/user-attachments/assets/fdc42833-6eed-4b1f-8f4f-87d72ea5378c" />

This article introduces the specific process of using IOT Tree Server to connect Siemens PLC S7-1200 through Siemens S7 Ethernet protocol.

# 1. Device and environmental preparation
## 1.1 PLC connection method

The Ethernet interface of Siemens S7-1200 series PLC is the core component of its communication function, supporting multiple industrial protocols and flexible network configurations. This interface is integrated on the CPU module and does not require additional slot expansion, making it suitable for small and medium-sized automation projects.

Communication protocol support: Supports PROFINET, TCP/IP, UDP, ISO on TCP, HTTP and other protocols for easy interaction with HMI, SCADA systems or other PLC devices.
Data transmission rate: 10/100 Mbps adaptive, meeting real-time control requirements.
Device connectivity: Supports up to 16 active connections and 3 passive connections (depending on CPU model).
Therefore, only the IP address of the PLC needs to be known, and the deployed IOT Tree can access this address normally to communicate with this PLC.

## 1.2 IOT Tree Preparation
The installation and configuration of IOT Tree Server software instance for connecting with PLC can refer to:

[document](https://github.com/bambooww/iot-tree/blob/main/web/doc/en/nav.md)

The following is the detailed configuration process for connecting the IOT Tree to the PLC S7-1200 via Ethernet after installation.

# 2 IOT Tree using Ethernet to connect PLC S7-1200 configuration process

Accessing IOT-Tree Management Address http://localhost:9090 After entering the administrator user password, enter the main management page. In the local project block, add a new project title: "Siemens S7-1200 Prj". As shown in the figure below:

<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/b0bb0e63-5860-4ea6-ab9c-0b5e44e9e890" />

## 2.1 Configuration Connector

Click on the Connector menu in the upper left corner, select "Tcp Client", and fill in the following information in the pop-up window, paying special attention to the IP address and external port of the PLC. As follows:

<img width="941" height="632" alt="image" src="https://github.com/user-attachments/assets/a4237930-ff06-48b2-976b-3d9bc099f1b3" />

After clicking OK, the connector configuration is completed:

<img width="387" height="101" alt="image" src="https://github.com/user-attachments/assets/611704d8-4653-4265-9be8-ace4d768c234" />

2.2 Configuring Channels and Devices

Next, we browse through the tree root nodes in the middle and right-click to select "New Channel". Fill in the following information in the pop-up window, where the driver clicks and selects "Siemens TCP/IP Ethernet".

<img width="964" height="546" alt="image" src="https://github.com/user-attachments/assets/5cf263da-5b9c-454e-bf58-c0e692c6fd2a" />

Then right-click on the channel "s7" and select "New Device" to add the corresponding PLC device. In the pop-up dialog box, fill in the following information:

<img width="973" height="544" alt="image" src="https://github.com/user-attachments/assets/0f93b696-b699-4fcb-9701-6612181c284d" />

After completion, the addition of channel nodes and PLC device nodes is completed. Then left click on the connection terminal of "c1" to connect to the connection terminal of this device "PLC1", and release the left button to establish the association for connecting to this device:

<img width="399" height="119" alt="image" src="https://github.com/user-attachments/assets/f4ca9b02-ff99-4a9b-905c-4c425b71041d" />

## 2.3 Configure collected data labels

Click to select the plc1 device node, and then add the data to be collected in the tags list on the right.

Click the 'Add Tag' button to bring up the following tag editing window.

<img width="949" height="543" alt="image" src="https://github.com/user-attachments/assets/8ee367c6-ad61-4392-a559-43ba283e2e72" />

```
The tag name must comply with the variable name specification; The address format filled in the address area is consistent with the specifications required by Siemens PLC. If you are unsure whether the address and data type are reasonable, you can click the "Automatically check address button". IOT Tree will determine the validity and standardize the format based on the current address content, and automatically set the data type. Of course, you can also click on Help to view the supported PLC address formats and ranges.
```

The following is the address format and range description document that pops up when clicking the help button:

<img width="736" height="569" alt="image" src="https://github.com/user-attachments/assets/e39f9bd7-0876-408f-b407-5bcbc848b48b" />

After confirmation, we added this tag:

<img width="745" height="139" alt="image" src="https://github.com/user-attachments/assets/40d373eb-b77d-42c4-b8ce-a15bebcf7919" />

If you don't have many data points to collect, you can simply configure all the tags(collection points) under the PLC device node. However, if there are many data points that need to be collected, it is recommended to add a tag group sub node under this device node for classification, and then add tags under different groups separately. The entire process can be completed by right clicking and using the menu items inside. We will not go into detail here. The final effect of configuring tags and tag groups is as follows:

<img width="892" height="288" alt="image" src="https://github.com/user-attachments/assets/f0c61562-ccd5-4465-836b-523601ef934c" />

**Note: For DB blocks, it is necessary to use TIA software without setting optimizations, so that fixed memory addresses can be allocated correctly.**

If the above configurations are correct and the on-site PLC has been powered on, starting this project to the running state, you can see that both the connector and channels have entered the running state, and the collected data of the tags will also be constantly updated and changed. This completes the on-site device connection.

**This project only discusses the access of S7-1200. In fact, an IOT Tree project can notify the access of various PLC data from multiple different brands by simply assigning different channels (drivers) and devices.**

## 2.4 Subsequent Data Processing

Based on the above basic device connection and device data organization configuration, you may need to use the following data next.

* Creating Configuration Monitoring HMI Based on Tags Data
* Share real-time tag data with other systems through relational databases
* Regularly sending collected data to the cloud through MQTT

Of course, there can be more subsequent data processing, which is basically achieved by combining and configuring the functional nodes provided by the message flow of IOT-Tree.
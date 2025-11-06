<img width="480" height="322" alt="image" src="https://github.com/user-attachments/assets/58b918e3-39bb-4a49-93d8-6f6b077d998b" />

​
This article introduces the specific process of using IOT-Tree Server to connect to Omron CP2E-N series through FINS protocol. It is also our actual project in which need to collect target PLC data and send it to their cloud system through MQTT protocol.

# 1. Equipment and environmental preparation
## 1.1 Omron PLC communication docking preparation
Omron CP2E-N series PLC supports Ethernet interface and directly supports FINS/TCP Ethernet communication protocol.

In the Omron PLC programming software CX Programmer project, double-click on "Settings" and find the "Built in Ethernet" page in the pop-up window. Set or view the IP address of this PLC (192.168.1.5 in this case), and the FINS protocol uses the default port 9600. As shown in the figure below:

<img width="675" height="588" alt="image" src="https://github.com/user-attachments/assets/ca88a1ab-d6cb-4533-923d-665d976d1f53" />

​## 1.2 IOT-Tree Instance Environment Preparation
The device running IOT-Tree instance in my project is an embedded ARM Linux edge computing small module, which is as follows:

<img width="214" height="508" alt="image" src="https://github.com/user-attachments/assets/cb76a73f-684c-4061-839e-a252361d4697" />
There are the following parameters that can directly support the operation of IOT Tree:

The overall size is 157 * 125 * 28mm
CPU Ruixin Micro RK3506J, 3* Cortex-A7@1.2GHz
Memory 512MB
Storage 8GB
Serial port 2 channels RS485
Ethernet 2-channel 10/100Mbps
Power supply 9V~36V wide voltage DC
Working temperature -40 ℃~85 ℃

On site installation only requires installation onto standard rails, coupled with a 24V DC power supply and network connection, to complete the hardware environment deployment. One network port of the edge device is connected to the user's local Ethernet network (IP address: 192.168.0.12) - supporting external Internet connection, and the other network port is connected to the PLC operating environment switch (IP address: 192.168.1.51). Two network ports are securely isolated using different network segments, which is very simple overall.

# 2 IOT-Tree access Omron PLC data configuration process
Accessing edge device management address http://192.168.0.12:9090 After entering the administrator user password, enter the main management page. In the local project block, add a new project title: "Omron PLC CP2E-N". As shown in the figure below:

<img width="744" height="187" alt="image" src="https://github.com/user-attachments/assets/679628e3-4372-42fc-a8d8-c496b2ff853c" />

Click on this project to enter the project management main page, and then we can start the specific configuration process.
<img width="887" height="574" alt="image" src="https://github.com/user-attachments/assets/a3e7afd2-e6e6-4806-9f38-76bc4da68730" />

## 2.1 Configuration Access

Because the FINS protocol is a TCP Server on the PLC side, the connector in the IOT-Tree project should use the TCP Client. Click on the connector menu in the upper left corner, select "Tcp Client", and fill in the following information in the pop-up window, especially noting that the host and port are the IP address of the PLC and FINS supports port 9600. As follows:

<img width="1016" height="664" alt="image" src="https://github.com/user-attachments/assets/3a3977fe-4101-4a57-9ebb-f85233ce2804" />

After clicking OK, the connector configuration is completed

## 2.2 Configuring Channels and Devices

Next, we browse through the tree root nodes in the middle and right-click to select "Add Channel". Fill in the following information in the pop-up window, where the driver clicks and selects "Omron FINS Ethernet TCP".

<img width="685" height="424" alt="image" src="https://github.com/user-attachments/assets/7b9c3661-ce29-4b15-89a0-5306e003608f" />

After confirmation, the addition of channel nodes is completed. Then left click on the connection terminal of ormoncc to the top of the connection terminal of channel ch, and release the left button to establish the association for connecting to this channel:

<img width="521" height="134" alt="image" src="https://github.com/user-attachments/assets/c4b3e389-0138-4e33-a1f9-e8b8c1e7c5a4" />

Next, we will add PLC devices under this channel: right-click on the channel ch and select "Add Device". Fill in the following information in the pop-up dialog.

<img width="925" height="557" alt="image" src="https://github.com/user-attachments/assets/989a4faf-e60d-40f1-b48a-31c0c87bf079" />

After completion, we can see this device node below the channel

<img width="168" height="73" alt="image" src="https://github.com/user-attachments/assets/6eeb0dc7-8809-4bc1-914d-7f52185350eb" />

Next, according to the requirements of the FINS protocol, we still need to modify some parameters. Click on the selected device PLC1, open the property page on the right, and modify the following parameters, which correspond to the IP address of the running IOT Tree device and the last value of the PLC IP address:

<img width="822" height="542" alt="image" src="https://github.com/user-attachments/assets/8bdb8798-092c-48cf-8a1e-121a35fb7e58" />

Click the "Apply" button in the upper right corner to save and complete the communication and device parameter configuration. Then, you can add the data tags that need to be collected under this device node.

## 2.3 Configure collected data tags

Click to select the "plc1" device node, and then add the data to be collected in the tag list on the right.

Click the 'Add Tag' button to bring up the following tag editing window.

<img width="1043" height="579" alt="image" src="https://github.com/user-attachments/assets/43e37c23-ec03-4b37-81bb-809da7b9b604" />

```
The tag name must comply with the variable name specification; The address format filled in the address area is consistent with the specifications required by Omron PLC. If you are unsure whether the address and data type are reasonable, you can click the "Automatically check address button". IOT-Tree will determine the validity and standardize the format based on the current address content, and automatically set the data type. Of course, you can also click on Help to view the supported Omron PLC address formats and ranges.
```
The following is the address format and range description document that pops up when clicking the help button:

<img width="918" height="549" alt="image" src="https://github.com/user-attachments/assets/a0d3090d-cc5b-4dbe-adb9-84ceac60e024" />

After click "Ok", we added this tag.

If you don't have many data points to collect, you can simply configure all the tags (collection points) under the PLC device node. However, if there are many data points that need to be collected, it is recommended to add a tag group sub node under this device node for classification, and then add tags under different groups separately. The entire process can be completed by right clicking and using the menu items inside. We will not go into detail here. The final effect of configuring tags and tag groups is as follows:

<img width="1006" height="454" alt="image" src="https://github.com/user-attachments/assets/0c730102-33d4-4839-84bd-da12136b0c4e" />

​
# 3 Uses message flow MQTT nodes to send data to the cloud

Please refer to the article for this section: [Pushing Data by IOT‐Tree message flow MQTT module nodes](https://github.com/bambooww/iot-tree/wiki/Pushing-Data-by-IOT%E2%80%90Tree-message-flow-MQTT-module-nodes)

This article provides a detailed explanation on how to use different strategies to send project data to the cloud through MQTT module nodes in IOT-Tree message flow, and receive cloud instructions for subsequent processing. And in this case, only the collected data needs to be packaged and pushed regularly, so we will not elaborate on it again.

​# 4 Other explanations
The device is running on site, and this project must automatically start after being powered on. You need to set this project to automatically start in the project list on the management main page:

<img width="703" height="173" alt="image" src="https://github.com/user-attachments/assets/08f97c64-c741-4423-adb5-221529e12a0c" />




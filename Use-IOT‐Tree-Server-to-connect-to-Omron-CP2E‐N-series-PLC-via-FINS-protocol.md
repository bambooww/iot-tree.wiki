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



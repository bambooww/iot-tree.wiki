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



A computer room automation monitoring project has just been implemented and completed recently. The main content includes computer room air conditioning docking monitoring, temperature and humidity monitoring UPS、 Monitoring of electrical current and water leakage for each cabinet.

These monitoring and control contents are ultimately consolidated into a touch computer and all installed on standard cabinets. Configure monitoring software to interface with SMS platform, enabling SMS reminders to be pushed for important situations

This article provides detailed explanations in multiple series based on the connected devices, hoping that you can refer to and easily handle similar projects.

# 1. Equipment selection
## 1.1 Air conditioning selection
The air conditioning equipment used in the computer room is VERTIV Liebert DME precision air conditioning. This air conditioner provides Modbus RTU or YDN23 electrical master protocol with RS485 interface. Just one two core shielded cable is needed for easy docking.

<img width="153" height="263" alt="image" src="https://github.com/user-attachments/assets/f4a6086b-8913-47ba-9939-900bd4cea7a9" />

## 1.2 UPS selection
The computer room uses APC UPS, and the host equipment is supported by AP9631 network management module. The interface of this network management module supports Modbus TCP protocol, and only one Ethernet cable is needed to connect to the internal network switch.
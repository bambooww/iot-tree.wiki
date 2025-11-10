A computer room automation monitoring project has just been implemented and completed recently. The main content includes computer room air conditioning docking monitoring, temperature and humidity monitoring UPS、 Monitoring of electrical current and water leakage for each cabinet.

These monitoring and control contents are ultimately consolidated into a touch computer and all installed on standard cabinets. Configure monitoring software to interface with SMS platform, enabling SMS reminders to be pushed for important situations

This article provides detailed explanations in multiple series based on the connected devices, hoping that you can refer to and easily handle similar projects.

# 1. Equipment selection
## 1.1 Air conditioning selection
The air conditioning equipment used in the computer room is VERTIV Liebert DME precision air conditioning. This air conditioner provides Modbus RTU or YDN23 electrical master protocol with RS485 interface. Just one two core shielded cable is needed for easy docking.

<img width="153" height="263" alt="image" src="https://github.com/user-attachments/assets/f4a6086b-8913-47ba-9939-900bd4cea7a9" />

## 1.2 UPS selection
The computer room uses APC UPS, and the host equipment is supported by AP9631 network management module. The interface of this network management module supports Modbus TCP protocol, and only one Ethernet cable is needed to connect to the internal network switch.

<img width="495" height="123" alt="image" src="https://github.com/user-attachments/assets/8a90582d-ee86-4f06-b635-64e5f2759671" />

## 1.3 Current Monitoring and AD Module Selection

The user requests to monitor the two-phase current of each cabinet, and therefore requires the UPS to configure an AC current detection module for the output of each cabinet. The user has 4 cabinets, so each cabinet requires a corresponding AC current monitoring module. The module we selected is a perforated current detection module, powered by 24V DC, with a range of 0-30A, converted to 4-20mA current signal output.

<img width="319" height="267" alt="image" src="https://github.com/user-attachments/assets/2a3bc852-c061-4478-8a56-3c1c24d38e80" />

In order to convert the four current signals, we also configured a multi-channel current signal conversion module, which enables the current signals to be converted into Modbus RTU output with RS485 interface.

<img width="191" height="316" alt="image" src="https://github.com/user-attachments/assets/5023116c-78e0-4104-a54b-06a010edfde5" />

## 1.4 Temperature and humidity sensor

Although the air conditioner also has these two parameters, users need to perform temperature and humidity monitoring remotely on the air conditioner. Therefore, we have configured a temperature and humidity sensor:

<img width="193" height="237" alt="image" src="https://github.com/user-attachments/assets/1f905d7c-a59d-4e95-be0c-9bf167af3a18" />

This sensor can be powered by 5-24V DC and output via RS485 Modbus RTU, making it easy to connect.

## 1.5 Leakage Monitoring Sensor

The computer room requires separate water leakage monitoring and alarm for the ceiling and floor. Therefore, we have equipped sensors for water leakage detection for both the ceiling and floor.

<img width="194" height="275" alt="image" src="https://github.com/user-attachments/assets/e12c7629-e574-4f23-8844-949fdf0930ff" />



We've completed the installation and configuration of the temp/humidity and water leak sensors, with data successfully retrieved via the serial server. Now we'll integrate the air conditioner.

## 1 Air Conditioner Circuit Connection

The selected unit is a VERTIV Liebert DME precision air conditioner, which provides an RS485 interface supporting Modbus RTU or the YDN23 protocol.
<img width="244" height="402" alt="image" src="https://github.com/user-attachments/assets/d5fb1b8a-1f94-4327-a9c1-20ec862bef72" />

Unlike the previous sensors, the AC unit has its own independent power supply. A single 2-core shielded cable connects it to the serial server in the monitoring box. We connect the AC to the serial server's COM2 RS485 port. Open the cabinet and locate the control board terminals J14-A and J14-B — these are the external RS485 interface.

<img width="639" height="1131" alt="image" src="https://github.com/user-attachments/assets/a66bc1ff-ae60-4891-a297-08499c8e0764" />

## 2 AC Modbus Protocol & Software Connection
### 2.1 Configuring Connection, Channel, and Device
The serial server's COM2 RS485 corresponds to IP:port 192.168.5.11:8002. First, check the AC's front panel for the factory RS485 baud rate and set it to 9600. Since the serial server uses a dedicated RS485 port for this bus, the AC's default address 1 is fine.

In the project management interface, click "Connectors" and select "TCP Client" (or right-click the "TCP Client" group and choose "Add Connection"):

<img width="1128" height="620" alt="image" src="https://github.com/user-attachments/assets/c10d36f9-f6df-4ff9-8f5b-cc6556c6ab50" />

Right-click the it_room root node, select "New Channel", create channel ch2 with the Modbus RTU driver:

<img width="1129" height="647" alt="image" src="https://github.com/user-attachments/assets/05f30295-0365-486c-991a-1dd9b131016e" />

Drag from the **ethcom2** connector to **ch2** to establish the link:

<img width="791" height="337" alt="image" src="https://github.com/user-attachments/assets/e39ad076-0d3f-40fd-81ae-c5bd64fe36f4" />

Now create the AC device. Right-click **ch2**, select "New Device", set Name=**air**:

<img width="1152" height="664" alt="image" src="https://github.com/user-attachments/assets/53df60f2-5d1b-43a4-8e78-8ab4d3fc3c2c" />

Click the air node and go to the [Tags] tab to add data tags.

The AC is complex with extensive protocol data — the alarm status space alone is 18 words (16 bits each). We only need key operational parameters for our clean computer room environment.

###  2.2 Configuring AC Device Data
#### 2.2.1 AC Running Status (40021)

Check whether the AC is running via address 40021. Read as int16, convert to bool (0=running).

<img width="991" height="123" alt="image" src="https://github.com/user-attachments/assets/fde1d89b-d4f6-4b1a-9245-b252b173e828" />

<img width="1139" height="969" alt="image" src="https://github.com/user-attachments/assets/378a4e51-02b2-4e22-b958-9df41ae12b9b" />

Name=run_b — Title=AC Running Status
Data type=int16 — R/W=Read Only
Address=40021
Transfer=js — Data type=bool

```
return $input==0;
```
#### 2.2.2 AC Operating Mode (40023)

<img width="980" height="95" alt="image" src="https://github.com/user-attachments/assets/49d5f2e5-00c9-41d2-a0a2-c1cee85556d7" />

Four bits in this value represent Cooling, Heating, Humidifying, and Dehumidifying. Define four bool tags: **mode_cold, mode_heating, mode_up_humidity, mode_down_humidity**.

<img width="1132" height="917" alt="image" src="https://github.com/user-attachments/assets/b984217d-d48e-4c83-a689-77c7decde559" />

Name=mode_cold — Title=Mode-Cooling
Data type=int16 — R/W=Read Only
Address=40023
Transfer=js — Data type=bool

```
return ($input & (1<<0)) > 0;
```
mode_heating:
```
return ($input & (1<<1)) > 0;
```
mode_up_humidity:
```
return ($input & (1<<2)) > 0;
```
mode_down_humidity:
```
return ($input & (1<<3)) > 0;
```
#### 2.2.3 Supply Voltage UA, UB, UC (40024-40026)

The AC uses three-phase power and monitors phase voltages. Raw values are 10x the actual value — divide by 10 to get float.

<img width="995" height="81" alt="image" src="https://github.com/user-attachments/assets/88fe44eb-63b6-4e43-9959-caaf4bec4a33" />

ua (UA, 40024):
```
return $input/10;
```
ub (UB, 40025):
```
return $input/10;
```
uc (UC, 40026):
```
return $input/10;
```

#### 2.2.4 Return Air Temp & Humidity (40031, 40034)

<img width="1072" height="149" alt="image" src="https://github.com/user-attachments/assets/3d14dee4-4380-4f4d-84b0-4f8548058047" />

bk_temp1 (40031):
```
return $input/10;
```
bk_humidity1 (40034):
```
return $input/10;
```

### 2.3 Final Tag List

<img width="1140" height="358" alt="image" src="https://github.com/user-attachments/assets/064d93a0-0c6e-4c50-a1d5-98ba69a1666f" />

3 Run Test
Power on the monitoring box (serial server starts) and the AC unit. Start the project. If everything is normal, all AC data will display correctly.

Try writing 16 (0x10) in the start_stop tag's Write column to start the AC, then 31 (0x1F) to stop it. This verifies remote control functionality.

For the temp_set tag, try writing a temperature value and verify it on the AC's front panel.

The AC integration is complete. Next, we'll tackle the current monitoring modules for each cabinet — these are special because the current modules output 4-20mA analog signals, which are converted to Modbus digital signals via an AD module.





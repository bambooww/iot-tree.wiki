<img width="979" height="486" alt="image" src="https://github.com/user-attachments/assets/0504300a-db21-486e-8915-4286f2ed088e" />

This article specifically introduces the use of MQTT module nodes through practical use cases.

# Background of Case 1

This case is an industrial site where IOT-Tree was used to access with Siemens PLC S7-1200 to obtain device related data in which uses the driver "Siemens TCP/IP Ethernet". The configuration data tags are as follows:

<img width="676" height="256" alt="image" src="https://github.com/user-attachments/assets/3909babd-cedf-473d-864e-24d1f555ae1f" />

The project requires on-site IOT-Tree instances to collect data and issue commands through the message interface provided by the cloud based MQTT Broker. Among them, the collected tag data is automatically pushed to the cloud server every 10 seconds, while the alarm tag must be immediately pushed to the cloud system as long as it is triggered. In addition, the cloud should be able to support pushing parameter adjustment instructions to on-site devices, and IOT-Tree should be able to modify some data points in the PLC based on the instruction message packet. All related message packets are in JSON format, and each message corresponds to the following topic:

|MQTT Topic | Topic Title | Topic Details | Remarks|
|----|----|----|----|
/Dev1/update | Device 1 data | Collected data pushed from industrial site IOT-Tree to cloud MQTT Broker, timed every 10 seconds | Producer|
/Dev1/alm | Device 1 alarm | Alarm data pushed from industrial site IOT-Tree to cloud MQTT Broker, both triggered and released | Producer|
/Platform/cd/chg-tar_temp | Cloud commands - modify target temperature | Commands pushed from the cloud to the industrial site IOT-Tree for modification | Consumers|

## 1.1 MQTT protocol
MQTT (Message Queuing Telemetry Transport) is a lightweight publish/subscribe message transport protocol designed for low bandwidth, high latency, or unstable network environments. Originally developed by IBM and Eurotech, it has now become an OASIS standard widely used in the Internet of Things (IoT), mobile applications, and embedded systems.

* MQTT Core Features
Lightweight: The minimum protocol header is only 2 bytes, suitable for devices with limited resources.
Publish/subscribe model: supports many to many communication, decoupling message producers and consumers.
Low power consumption: Suitable for battery powered devices such as sensors and wearable devices.
Three types of Quality of Service (QoS):
QoS 0: Maximum once (message may be lost).
QoS 1: At least once (ensuring delivery, possibly repeated).
QoS 2: Exactly once (strictly guaranteed not to repeat).
Keep messages: Brokers can store the latest messages for new subscribers to immediately access.

* MQTT basic components
Client: A device or application that publishes or subscribes to messages.
Broker: an intermediate server responsible for receiving, filtering, and forwarding messages.
Topic: The classification identifier of a message, using a hierarchical structure (such as sensor/competition).

* Working principle of MQTT
The client connects to the proxy through TCP/IP and subscribes to topics of interest.
The publisher sends a message to the topic, and the agent forwards the message to all subscribers.
Support wildcard characters:+matches single-layer, # matches multi-layer (such as sensor/#).

# 2 MQTT module node configuration
## 2.1 Adding MQTT module nodes

In the bottom left corner of your IOT-Tree project management page, you can add a message flow. After clicking, you can see the specific configuration UI of the message flow. You can select the "MQTT" node under the network category in the list on the left side of the configuration UI, and drag it to the configuration area to complete the node addition. As shown in the figure below:

<img width="514" height="457" alt="image" src="https://github.com/user-attachments/assets/82d3e4e4-28e4-48f4-83c3-d7e9e0b9c951" />

Double click the MQTT node you just added to see the configuration dialog pop up. You can configure it in detail inside.

## 2.2 Configuring MQTT

### 2.2.1 Configuration Description

<img width="834" height="609" alt="image" src="https://github.com/user-attachments/assets/e6e738c0-8d88-4919-b8da-d0449ee60a9b" />

In the MQTT node pop-up dialog, you can set the MQTT Broker and port, and currently this node supports user and password authentication methods. These contents need to be set according to the relevant information provided by the broker.

At the bottom of the dialog, there are two configuration areas for producers and consumers, which correspond to the topic list for sending data and the topic list for listening and receiving messages for this MQTT, respectively. Click the "Add" or "Modify" button on an existing theme to add or edit the corresponding theme information.

### 2.2.2 Producer and Consumer Theme Editing

<img width="735" height="381" alt="image" src="https://github.com/user-attachments/assets/eab917f0-fedd-4e39-aa4b-1299e46c9989" />

### 2.2.3 Associate nodes after configuration

After all the above configurations are confirmed, you can see that this MQTT module node will automatically generate several associated nodes, each corresponding to a topic. If it is a producer theme, the node has an input port that can receive input messages in the message flow and push them; For consumer themes, the generated nodes will have output ports. If a node receives a data packet from the server-side MQTT Broker, it will output a message on the corresponding node port, which can be processed by other nodes in the message flow.

<img width="418" height="332" alt="image" src="https://github.com/user-attachments/assets/8f5609e5-e723-4100-9a48-89290526f561" />

# 3. Exchange of message flow data

With the three automatically generated topic nodes above, we can configure the relevant nodes based on the tag data and alarm tags that need to be collected in the project to complete the final running process.

## 3.1 Setting of timed data collection and transmission

<img width="891" height="91" alt="image" src="https://github.com/user-attachments/assets/0e0bb5d1-3e15-4ea9-a7d3-a56c590df16d" />

Add a "timer trigger" node and configure the trigger time interval to be 10 seconds; Subsequently, a tag reading filter node will be added, which can filter the required tags and automatically generate JSON data output. Then connect this JSON data output to the input of the "/dev1/update" topic node. This completes the function of collecting data every 10 seconds and pushing it to the cloud.

## 3.2 Alarm data trigger/release sending settings

<img width="574" height="83" alt="image" src="https://github.com/user-attachments/assets/5631dd19-54d3-4c52-9702-73d27be22d61" />

Add the 'Tag Event/Alarm Trigger' node and connect both the trigger output and release output to the '/dev1/alm' topic node. In this way, when the project tag alarm is triggered and released, corresponding JSON messages will be automatically pushed.

## 3.3 Cloud based instruction reception and processing

<img width="711" height="100" alt="image" src="https://github.com/user-attachments/assets/e59ccafe-57cf-46f3-91e7-4c6751479e25" />

When the cloud sends the "/flat/cmd/chd_tar_temp" topic message, this topic node will output the command data from the cloud on the output port. Therefore, behind this node, a "Tag Writer" node is added, which can internally configure the tag content to be written according to the JSON data format (this will also write specific instructions to the PLC).
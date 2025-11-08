This article introduces the use of OPC UA Server service within IOT-Tree Server, which supports project data to be output externally through OPC UA. This feature is similar to Keyware software - IOT-Tree is essentially an OPC UA software, and any devices(embedded) running IOT-Tree in industrial sites can also be used as OPC UA gateways.

# 1 Introduction to OPC UA
OPC UA（Open Platform Communications Unified Architecture） It is a cross platform industrial communication standard used to achieve secure and reliable data exchange between devices, systems, and services. It was developed by the OPC Foundation to address the limitations of traditional OPC (such as OPC DA) and support the needs of modern Industrial Internet of Things (IIoT).

* Core Features
Cross platform: Supports Windows, Linux, embedded systems, etc., without relying on specific operating systems.
Security: Built in encryption (TLS/SSL), authentication (X.509 certificates), and permission management.
Information modeling: Describing complex data structures through Address Space, supporting custom objects and variables.
Scalability: It can integrate real-time data, historical data, alarms, events, and other functions.

* Technical Architecture
Communication protocol: Supports TCP, HTTP/S, and WebSocket to adapt to different network environments.
Information Model: Build a hierarchical data model based on nodes and references, compatible with OPC Classic and industry standards such as PLCopen and ISA-95.
Service set: Provides basic services such as discovery, read/write, subscription, as well as advanced functions such as method invocation.

* Application scenarios
Industrial Automation: Connecting PLCs, sensors, and SCADA/MES systems.
Intelligent manufacturing: achieving device interoperability and digital twin.
Energy management: Monitor the status of power equipment and energy consumption data.

* Compared with traditional OPC
OPC DA: Windows only, dependent on COM/DCOM, no built-in security mechanism.
OPC UA: Platform independent, supports complex models, high security, suitable for cloud deployment.

# 2 IOT-Tree supports OPC UA output
IOT-Tree Server directly provides external OPC UA Server support, which is provided through built-in Service mode. In the main page of IOT-Tree Server management, click the "Settings" button of "Service Program" to see the "OPC UA Server" service program in the pop-up dialog box column. You can set the parameters or control the start and stop of this service program. As shown in the picture:

<img width="1029" height="417" alt="image" src="https://github.com/user-attachments/assets/e120f8ce-022a-4a56-b3e5-5efba407c3df" />

This service can output organizations and data in one or more projects in IOT-Tree Server in OPC UA format

# 3. Set up OPC UA Server

Click the edit button to bring up a detailed parameter setting dialog:

<img width="698" height="715" alt="image" src="https://github.com/user-attachments/assets/60871701-c967-4f7d-b722-c9cbb5d59bbe" />

By default, OPC UA Server is not enabled and uses port 4840. You can modify the port and activate OPC UA Server.

You can set the user authentication required for OPC UA Client access, with each line representing a user and password, in the following format:

```
user1=password11
user2=xxxxxxx
```
In the project list, you can see all the projects included in this IOT-Tree instance. You can check the items that require external OPC access.
The trust certificate and denial certificate below are the certificate management required for OPC UA Client to access this OPC UA Server. Please refer to the following content for details.

After successfully setting the above parameters, click the start service button in the Service list. Once successful, this IOT-Tree Server instance will support OPC UA Server

<img width="1443" height="281" alt="image" src="https://github.com/user-attachments/assets/f953bebc-74ee-4b3c-8cad-dd20c80f7fc5" />

# 4. Accessing with OPC UA Client

You can install a "Matrikon OPC UA Explorer" software on your computer, which is used as the OPC UA Client in this article. Open the software and click "Add New Server". You can see that the "Connect Server" area on the right directly displays the Local Discovery list, because the OPC UA Server port configured above is the default port, and this client software runs on the same computer as IOT-Tree. Therefore, this client can directly discover the server that we have configured. If it is not the default port or on a different computer, you can manually enter the host and port, and click "Search" to find the corresponding server. As shown in the figure below:

<img width="690" height="593" alt="image" src="https://github.com/user-attachments/assets/7d9099f6-c669-4815-b0bb-f687be361c4b" />

Among them, by expanding the corresponding IOT-Tree OPC Server node, you can see the access method corresponding to this node. There are anonymous access, signed (certificate) access, signed (certificate) and encrypted access inside.

Below, you can also fill in the username and password required to connect to the server, which needs to match the user password configured above.

According to the above figure, we have selected a signature (certificate) and encrypted access method, and filled in the user and password. Click the 'Connect' button. You can see that it has failed, as shown in the following figure:

<img width="688" height="105" alt="image" src="https://github.com/user-attachments/assets/209c007d-0386-4b61-8519-0d9580e908e5" />


<span style="color:red;">
This is because under the certificate verification connection method, the client will automatically create a certificate and submit it to the OPC UA Server, but the server will automatically record the certificate for the first access and directly reject it. You need to credit the new client certificate on the IOT-Tree OPC UA Server management end
<span>

Returning to OPC UA Server service management, click the edit button and you will see a change in the pop-up dialog: a connection certificate appears in the rejected certificate list. You only need to click the up arrow button, set the trust, and transfer this certificate to the trust list to complete the credit operation for accessing the client. As shown in the figure below:

<img width="688" height="346" alt="image" src="https://github.com/user-attachments/assets/51c0f987-8b7b-43cb-9da0-9946b0aa9d8f" />

Return to the "Matrikon OPC UA Explorer" software (note to enter the user password), click the "Connect" button again, and you will find that the connection is successful. If the connection is successful, you can find the corresponding project in the tree directory in the upper right corner and expand to set the nodes that need to be listened to. As shown in the figure below:

<img width="691" height="328" alt="image" src="https://github.com/user-attachments/assets/1b834811-2f32-4fca-8bc0-3b66f57f89dd" />

Attention: Please start the IOT-Tree internal project and enter normal operation mode, then you can view the data changes of the monitoring nodes on this client side. Therefore, it can be considered that this OPC UA Server is running normally and can provide standard OPC UA interfaces for other systems such as ERP, MES, device management software, etc.



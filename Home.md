Welcome to the Documentation wiki!

# Hardware

## Delivery and Pickup Station (DPS)

+ Description: Constraints I/O unit, color recognition, and NFC reader; used for identification and recording of work pieces
- Tasks: Detect workpieces, assign color data, and store data on NFC tags
![DPS](https://github.com/AStevePlayer/Documentation/blob/main/8-DPS.png?raw=true)

## Vacuum Gripper Robot (VGR)

+ Description: 3-axis robot with pneumatic cylinders and a 3/2-way solenoid valve for suction
- Tasks: Transporting goods to all of the different parts of the Factory
![VGR](https://github.com/AStevePlayer/Documentation/blob/main/3-VGR.png?raw=true)

## High-Bay Warehouse (HBW)

+ Description: Storage area with retrieval function with stacker crane. Also holds one of the environmental sensors for the Factory
- Tasks: Organizing and storing workpieces
![HBW](https://github.com/AStevePlayer/Documentation/blob/main/4-HBW.png?raw=true)

## Multi-Processing Station with Oven (MPO)

+ Description: Uses kiln, turntable, and separate VGR; kiln heats work piece, VGR moves to turn table for milling, conveyor takes to SLD
- Tasks: Heat, move, mill, and eject workpieces
![MPO](https://github.com/AStevePlayer/Documentation/blob/main/5-MPO.png?raw=true)

## Sorting Line with Color Detection (SLD)

+ Description: Components are sorted by reflection (with consideration to ambient lighting). Sorting line starts when the photoelectric barrier is interrupted
- Tasks: Detect color, sort, and eject workpieces based on color
![SLD](https://github.com/AStevePlayer/Documentation/blob/main/6-SLD.png?raw=true)

## Sensor Station with Camera (SSC)

+ Description: Monitors factory conditions: air temp, humidity, pressure, quality, and brightness. Sits on top of the MPO
- Tasks: Measure environmental factors, control camera, and display data
![SSC](https://github.com/AStevePlayer/Documentation/blob/main/7-SSC.png?raw=true)

# System Architecture

![System Architecture](https://github.com/AStevePlayer/Documentation/blob/main/system_overview.png?raw=true)

# Components

## Node-Red

For the implementation of the dashboard, Node-Red was used. This is not the Node-Red instance that was linked with the factory and is local on the raspberry pi. This is the Node-Red instance that is located on an EC2 instance at AWS. A significant benefit of Node-Red is its capacity to facilitate the transmission and reception of messages through a dashboard. AWS Grafana, for instance, is only capable of visualising messages in its standard version and does not possess the functionality to send messages itself. It is possible for Node Red to incorporate this within a single toll. in later chapters, the reader will be instructed on the methods by which Node Red can be installed on AWS. Node-Red is a visual programming environment for creating IoT applications and flow-based automation. It enables users to establish connections between various devices and services by dragging and dropping nodes within a graphical editor to create workflows. Node-Red is based on Node.js and provides a palette of pre-defined nodes for functions such as data processing, database access, HTTP requests, email dispatch, and many others. These nodes can be connected to create complex automations without requiring extensive programming knowledge.

## Docker

Docker provides the ability to package and run an application in a loosely isolated environment called a container. The isolation and security allow multiple containers to run simultaneously on a single host. Containers are lightweight and contain everything needed to run the application, eliminating dependencies on pre-installed elements. Containers can be used simultaneously by different users, ensuring that each user receives the same container functioning in the same way. The separation of applications from the underlying infrastructure enables rapid deployment of software. Infrastructure management can thus be handled in the same way as application management. Using Docker methods for deployment, testing, and delivery of code enables a significant reduction in the time between writing code and running it in production.

## Amazon Web Services

The architecture of the implemented system is based on a modular and cloud-native approach using various Amazon Web Services (AWS) components to ensure flexibility, scalability, and vendor independence.

## AWS IoT Core

This service serves as the MQTT entry point to the cloud. It ingests messages published by the factory and ensures secure, low-latency communication between devices and the cloud.

## IoT Rules Engine

Acting as a message router, the IoT Rules Engine filters and forwards MQTT messages to downstream services based on defined SQL-like rules.

## AWS Cloudwatch

AWS CloudWatch is a monitoring and observability service that collects and tracks metrics, logs, and events from AWS resources and applications. It is also used for debugging and analyzing error messages, helping to identify and resolve issues in cloud-based systems.

## AWS IAM

AWS IAM is a service that enables secure control of access to AWS resources by managing users, groups, roles, and permissions. It allows administrators to define who can access specific resources and under what conditions, ensuring secure authentication and authorization within the AWS environment.

## AWS Sitewise

AWS SiteWise is a managed service that collects, organizes, and analyzes data from industrial equipment at scale. It is also used to ingest and structure equipment data into AWS IoT TwinMaker, enabling the creation of digital twins for real-time monitoring and visualization of industrial operations.

## AWS Lambda

Lambda functions process incoming MQTT messages by converting or enriching the data. These functions run automatically when triggered by incoming messages from the Rules Engine.

## Amazon Managed Grafana

Timestream data is visualized in real time using Amazon Managed Grafana. It provides dashboards to monitor key performance indicators and system behavior.

## AWS IoT TwinMaker

This service is used to create a digital twin of the physical factory. It enables the visualization of a 3D model that reflects real-time data from the system.

## Amazon EC2

A virtual EC2 instance is used to run Node-RED inside a Docker container. This allows for flexible deployment and environment isolation.

## Amazon Virtual Private Cloud

The entire cloud infrastructure is encapsulated within a Virtual Private Cloud to ensure secure and private networking between all AWS components.

# Access

Use HTTP

+ IP address: `52.58.103.183`
> [!WARNING]
> IP address keeps changing.
+ Port: `80`
+ Link to the back: `http:52.58.103.183:80`
+ Link to the front: `http:52.58.103.183/ui:80`
+ Username: `admin`
+ Password: `#Nodered_fabian_25`

# Use/Monitor

Once at the front, you will be able to see and control some parts of the factory which includes:

## Active Unit

Displays the current operational status of key factory modules such as the VGR, HBW, SLD, and MPO. Colored indicators show whether the unit is active, in default mode, or in an error state.

![Active Unit](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_active_unit.png?raw=true)

## Stock Information

Shows detailed metadata (ID, state, type) for each stock location (A1–C3). These values are extracted from incoming MQTT messages and updated dynamically.

![Stock Information](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_stock_information.png?raw=true)

## Stock View

Provides a visual representation of the current storage status. Colored boxes (e.g., blue for type “BLUE”, red for “RED”) indicate the type of part stored in each slot, enabling operators to assess inventory at a glance.

![Stock View](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_stock_view.png?raw=true)

## Order

Allows users to initiate an order by selecting a color-coded part. It also shows availability information below each color, including an “in stock” or “not in stock” indicator.

![Order](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_order.png?raw=true)

## Sensors

Displays current sensor readings such as temperature, humidity, air pressure, and brightness. Timestamps are shown for each sensor update, indicating when the data was last received.

![Sensors](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_sensors.png?raw=true)

## Cam

Embeds a real-time camera feed from the factory floor, allowing visual inspection of the model and process flow.

![Cam](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_cam.png?raw=true)

## NFC

Supports the reading and deletion of Near Field Communication (NFC) tags.

![NFC](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_nfc.png?raw=true)

## Acknowledge

Allows acknowledgment (ACK) button to manually reset certain factory states or errors.

![Acknowledge](https://github.com/AStevePlayer/Documentation/blob/main/dashboard_acknowledge.png?raw=true)

# Program

## TXT Controller

### Communication Interfaces

+ The TXT controller acts as a local MQTT broker, bridging the factory and fischertechnik cloud
+ The TXT and PLC communicate via an IoT gateway using the OPC/UA protocol

![Block Diagram](https://github.com/AStevePlayer/Documentation/blob/main/9-BlockDiagram.png?raw=true)

### Network Structure

- All factory components communicate through I/O and the TXT controller, which connects to the fischertechnik cloud
- For administrative tasks, access the TXT controller while connected to the TPLink

![Network Diagram](https://github.com/AStevePlayer/Documentation/blob/main/10-NetworkDiagram.png?raw=true)

### TXT Controller Access

Connect to the TPLink's Wi-Fi
+ SSID: `TP-Link-DACE-5G`
+ Password: `62021463`

Use SSH
* Username: `ft`
* IP address: `192.168.0.10`
* Command: `ssh ft@192.168.0.10`
> [!WARNING]
> Must be connected to TPLink
* Password: `fischertechnik`

## Automation

After having accessed the back, you will be able to see and edit various parts of the Node-RED configuration. If you click and view an `inject` node, you will be presented with an option at the bottom to control the times that node will ‘Inject’. Here, you have the ability to make that respective part of the factory run by itself after a certain period of time. You even have the power to have it continue running at customized time intervals. The same can be done to every part of the factory if needed.

![Inject](https://github.com/AStevePlayer/Documentation/blob/main/Inject.png?raw=true)


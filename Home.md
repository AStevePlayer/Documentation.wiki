Welcome to the Documentation wiki!

# Access

1. SSH into the TXT Controller:

- Hostname: `192.168.0.10`
- Username: `ft`
- Password: `fischertechnik`
- Command: `ssh ft@192.168.0.10`

2. Access Logs

- Example log file path: `workplace/gatewayplc/log.txt`
- To monitor logs in real-time:
`tail -f workplace/gatewayplc/log.txt`

# System Architecture

![System Architecture](https://github.com/AStevePlayer/Documentation/blob/main/system_overview.png?raw=true)

# Components

+ Node-Red

+ Docker

+ Amazon Web Services

+ AWS IoT Core

This service serves as the MQTT entry point to the cloud. It ingests messages published by the factory and ensures secure, low-latency communication between devices and the cloud.

+ IoT Rules Engine

Acting as a message router, the IoT Rules Engine filters and forwards MQTT messages to downstream services based on defined SQL-like rules.

+ AWS Cloudwatch

AWS CloudWatch is a monitoring and observability service that collects and tracks metrics, logs, and events from AWS resources and applications. It is also used for debugging and analyzing error messages, helping to identify and resolve issues in cloud-based systems.

+ AWS IAM

AWS IAM is a service that enables secure control of access to AWS resources by managing users, groups, roles, and permissions. It allows administrators to define who can access specific resources and under what conditions, ensuring secure authentication and authorization within the AWS environment.

+ AWS Sitewise

AWS SiteWise is a managed service that collects, organizes, and analyzes data from industrial equipment at scale. It is also used to ingest and structure equipment data into AWS IoT TwinMaker, enabling the creation of digital twins for real-time monitoring and visualization of industrial operations.

+ AWS Lambda

Lambda functions process incoming MQTT messages by converting or enriching the data. These functions run automatically when triggered by incoming messages from the Rules Engine.

+ Amazon Managed Grafana

Timestream data is visualized in real time using Amazon Managed Grafana. It provides dashboards to monitor key performance indicators and system behavior.

+ AWS IoT TwinMaker

This service is used to create a digital twin of the physical factory. It enables the visualization of a 3D model that reflects real-time data from the system.

+ Amazon EC2

A virtual EC2 instance is used to run Node-RED inside a Docker container. This allows for flexible deployment and environment isolation.

+ Amazon Virtual Private Cloud

The entire cloud infrastructure is encapsulated within a Virtual Private Cloud to ensure secure and private networking between all AWS components.

# Use

How to use.

# Program

How to program.

# Monitor

How to monitor.

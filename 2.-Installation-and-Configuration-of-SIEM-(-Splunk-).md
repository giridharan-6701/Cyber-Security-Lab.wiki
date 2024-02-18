### Usage of SIEM Tool

1. Log and Data Analysis
2. Real-time Monitoring and Alerting
3. Operational Intelligence
4. Custom Dashboards and Reporting
5. Real-Time Visualizations

***

### Components of SIEM Tool

* Forwarders: Collect Data from various sources and send it to Splunk Indexer

* Indexers: Store and Index the data for fast search and monitoring purpose

* Search Head: Interface for users to search, visualize, and analyze data.

* Splunk Apps/ Add-on: Plugin can be added for specific task

* Deployment Server: Manages configurations and updates across multiple Splunk Instances

***

### Architecture of SIEM Tool:

* Forwarders - collect data from sources.

* Indexers - store and index the data.

* Search Heads - provide the interface for users to interact with and analyze the indexed data.

***

### Advantages:

* Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.

* Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.

* Can add multiple Plug-ins so we can create our own customized dashboards

* Search Capabilities - Powerful search language (SPL) for complex queries and analytics.

* Large community support and numerous pre-built apps and integrations.

***

### Disadvantages:

* Licensing costs can be significant for large-scale deployments.

* Setting up and maintaining Splunk in a distributed environment can be complex.

* Requires significant hardware resources, especially for large deployments.

* There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches.

***

### Features:

* Search Processing Language (SPL): Allows complex querying and analysis.

* Customized Dashboards: Enables creation of customizable visualizations and dashboards.

* Machine Learning Toolkit: Allows predictive analytics and anomaly detection.

* Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).

* Security and Compliance: Provides features for securing data and meeting compliance requirements.

***

### **Configuration and Installation**

**Splunk Enterprise Edition (Windows)**

We need to Download Splunk Enterprise Edition and Install it in windows machine as it serves as server, and need to install Splunk Universal Forwarder in Kali Linux as its serves as user.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/021f656b-66a7-408e-b507-1107144b78bf)

The Above is the Splunk Enterprise Edition Dashboard, Navigate to Settings > Forwarding and Receiving > Receive Data > Configure Receiving Set Port 9997 to receive logs from kali machine.

**Splunk Universal Forwarder (Kali Linux) **

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/2543f6ab-d60c-4f9b-a3d8-eff33a690e65)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/dc62cd06-8069-437a-bf6a-35f5cafab356)


Add the forward server and deploy and set deploy poll by entering the above commands:

`sudo ./splunk add forward-server 10.11.129.158:9997` (Window's IP)

`sudo ./splunk set deploy-poll 10.11.137.117:8089` (Kali's IP)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/710aafa4-cc48-487d-8ac0-8a4671eb0f8d)

Add directory /var/log so that the splunk has access to the logs.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/d16eab3c-d68d-4c9d-ae59-6dc54c3827f8)

In Windows Machine Open Splunk Dashboard Navigate to Search & Reporting to see the logs. If we need to view the entire logs of a system, then enter index="main" in the search section.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/7003c0ca-1b4f-4bf9-9f1a-5dd9ce1d8bd3)


## Use the tool NMAP [Command line only] to perform the below task. Run Wireshark in the background and capture only the necessary packets to showcase for the corresponding question.

### a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.

**Subnetting is the process of creating a subnetwork (also known as a subnet) within a network. Network interfaces and devices within a subnet can communicate with each other directly. Routers facilitate communication between different subnets.**

To Determine the services running on the specific system in the subnet the following command can be used:
`sudo nmap -sV 192.168.1.1/24`

`-sV stands for Service Scan`

`/24 notation scans the entire subnet`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/e1e55761-cb69-4ef6-925a-6a43ce03fd07)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/7c629268-cbee-4b7f-87e8-04fef973d14d)


### b) What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host.


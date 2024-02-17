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

A firewall is like a security guard for your computer or network. It's a piece of software or hardware that keeps an eye on the data coming in and going out. If it sees anything suspicious, it blocks it from getting in or out, kind of like a bouncer at a club.

There are a few types of firewalls:

Packet-filtering firewalls: These check each packet of data coming into or leaving the network and decide whether to let it through based on predetermined rules. It's like looking at the envelope of a letter to see if it's allowed to enter or leave.

Proxy firewalls: These act as intermediaries between your computer and the internet. When you request data from the internet, the firewall gets it for you and then sends it to you. This way, it can check the data for threats before passing it along to you.

Stateful inspection firewalls: These keep track of the state of active connections and make decisions based on the context of the traffic. It's like remembering who's already been allowed into the party and making sure they're behaving themselves.

Web Application Firewalls (WAF): These are specifically designed to protect web applications from a variety of attacks such as cross-site scripting (XSS), SQL injection, and other common web exploits. WAFs analyze HTTP requests and filter out potentially malicious traffic before it reaches the web application. It's like having a security guard specifically trained to spot and block suspicious activity targeting the web applications running on your server.

The Nmap command to identify whether the target system is using firewall or not can be determined by the flag:

`-sS flag SYN Scan`, If the target machine is using firewall, nmap cannot determine whether the STATE is open or closed, it will be labelled as Filtered.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/e625d28f-df2d-4e25-b311-7443036273b7)

### c) Use the NMAP command to scan a network and determine which devices are running.

namp command - `sudo nmap -sn 192.168.1.7/24`

`-sn flag performs the PING scan`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/56448b2b-ebdb-443f-a3ce-75d4d0e28671)

### d) What are vertical and horizontal scanning?

`Vertical scanning`, or service scanning, focuses on thoroughly examining a single host to identify all its open ports and running services. This method enables a comprehensive analysis of the individual host, including details such as service versions, operating system, and other pertinent information.

On the other hand, `horizontal scanning`, or port scanning, involves scanning numerous hosts to locate a particular open port or set of ports. This technique provides a rapid overview of the network or hosts that may harbor a specific service or vulnerability.

### e) Use the NMAP command to scan multiple hosts. [HINT: Add hosts into a file and scan it].

Step 1, Adding host to the `/etc/hosts`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/144ed731-2f45-493f-a946-488c2a4ea521)

Step 2, The nmap command to scan the multiple host are `sudo nmap metasploitable.vuln localhost`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/1027495d-b9af-44ad-994c-d1549f78db80)

### f) Use NMAP commands to export the output in XML format.

`-oX flag can be used to store the output in the XML Format`

command: `sudo nmap -oX /home/kakashi/Desktop/nmapresult.xml metasploitable.vuln`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/3d341999-59b7-4e60-b611-0a1d3f531748)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/b8a5f4f7-a870-4836-8633-7797ea3e45c4)

### g) Use the NMAP command to get OS information about a host.

`-O flag can be used to get the OS Information of the target system.`

nmap command: `sudo nmap -O metasploitable.vuln`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/bb1e001e-3f28-4200-a956-668f4028f0b3)

### h) Explain ping sweeping and Perform ping sweeping using Nmap.

Ping sweeping is a network scanning technique used to discover live hosts within a specific IP address range. It involves sending ICMP echo requests (pings) to multiple IP addresses in sequence and analyzing the responses to determine which hosts are online. Ping sweeping helps in identifying active hosts on a network and is often used as a preliminary step in network reconnaissance.

Nmap command: `sudo nmap -sn 192.168.1.7/24`

`-sn` flag is used for PING Scan.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/e1e55761-cb69-4ef6-925a-6a43ce03fd07)


### Try these below questions after completing the above commands.

### 1. What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprint detection using NMAP.

* A WAF or web application firewall helps protect web applications by filtering and monitoring HTTP traffic between a web application and the Internet. It typically protects web applications from attacks such as cross-site forgery, cross-site-scripting (XSS), file inclusion, and SQL injection, among others.

* By deploying a WAF in front of a web application, a shield is placed between the web application and the Internet. While a proxy server protects a client machine’s identity by using an intermediary, a WAF is a type of reverse-proxy, protecting the server from exposure by having clients pass through the WAF before reaching the server.

* A WAF operates through a set of rules often called policies. These policies aim to protect against vulnerabilities in the application by filtering out malicious traffic. The value of a WAF comes in part from the speed and ease with which policy modification can be implemented, allowing for faster response to varying attack vectors; during a DDoS attack, rate limiting can be quickly implemented by modifying WAF policies.

Nmap command to perform WAF fingerprinting: `sudo nmap --script=http-waf-detect metasploitable.vuln`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/8cf12967-176a-435e-be69-c4d0a8a15373)


### 2. What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE.

EXIF stands for Exchangeable Image File Format. Every time you take a picture with your digital camera or phone, a file (typically a JPEG) is written to your device’s storage. In addition to all the bits dedicated to the actual picture, it records a considerable amount of supplemental metadata as well. This can include date, time, camera settings, and possible copyright information. You can also add further metadata to EXIF, such as through photo processing software.

Nmap command to perform EXIF data of images on a website: `nmap -p80,443 --script=http-exif-spider metasploitable.vuln`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/46e8ec47-77f7-4598-b939-74eca3f16eda)

### 3. Use NMAP NSE to find all subdomains of the website.

Nmap command to find all subdomains of the website: `sudo nmap --script dns-brute.nse saveetha.ac.in`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/be6644d6-6d7a-429a-a7bd-5c2651794785)

### 4. Perform a vulnerability scan on the target host using NMAP NSE.

Nmap command to perform Vulnerability scan on the target host: `sudo nmap --script vuln metasploitable.vuln`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/ad641e2e-407a-40ec-9ae5-7b277ea23b7e)


1. Use the arpspoof tool to perform the following attacks [10 Marks]
a. Use ARP packets to perform the DNS spoofing attack. Whatever the
website the user types, it should navigate to
http://testphp.vulnweb.com/login.php as a part of the attack.

Before Arpspoofing the Arp Table of the Victim Machine is,

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/33485b1b-6994-4fa4-8f2f-bd24a626799e)

we need to perform scanning of available machines in the network by using
the above command.
Here the victim address is 10.0.2.5 and the default gateway is 10.0.2.1
In next step we need to perform arp spoofing.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/0e43d26d-0416-4a3f-836e-e28f125a3a73)

The function behind this command is that we are conveying to the victim (10.0.2.5) that the
MAC address associated with the ip address 10.0.2.1 is mine.


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/a6815fdb-e8d9-40e1-b525-a6c4c060984f)

So after successfully performing this arpspoof when we check the arp table of the victim both
default gateway and attacker’s ip will be same.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/49c08a79-37a1-4840-881f-881dba1dcfbc)

Now when the victim searches for a particular or any website it has to be redirected to the
website decided by the attacker.

We are creating a file called spoof.txt, where we are storing the domain name and
corresponding IP address for DNS server to resolve.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/ba80f437-f963-4ec8-8449-dd07bcab2969)

Here when a DNS request is made by the victim, the request is transferred to the attacker.
instead of the DNS server or local resolver. By this we can conclude that the DNS is spoofed.

b. Use ICMP Packets to perform only DDOS attacks over the victim.

Creating Python Script for Performing the DDOS Attack,

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/96932958-70d6-4739-93d7-fc7a451f2167)


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/06de4df0-34e4-4a21-9fb0-fba145f13669)


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/5b7ebae2-b6e9-47d4-8529-6585e56efbf9)


2. Use Splunk to answer the following questions:

a. Capture these above attacks using Splunk in an active or passive method. (10 Marks)

Analyzing the Attack in passive mode by capturing the attack traffic in the victim Machine and Analyzing it in splunk Dashboard.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/b6054cc8-5d81-4077-9ef0-3601ce1f4afe)

b. Identify and Analyse the Indicator of Compromise for the attack. (5 Marks)

* An Indicator of Compromise (IoC) is any piece of evidence or anomaly that suggests a network intrusion or security breach has occurred. IoCs can take various forms, including:
* File Hashes: Hash values of known malicious files or executables found on systems.
* IP Addresses: IP addresses associated with malicious activity, such as command and control servers or sources of malicious traffic.
* Domain Names: Domain names linked to malicious activities, phishing campaigns, or hosting malicious content.
* URLs: URLs used in phishing emails or websites hosting exploit kits or malware payloads.
* File Paths: Unusual file paths or directories commonly used by malware for persistence or data exfiltration.
* Network Traffic Patterns: Anomalous network traffic, such as unusual spikes in DNS queries, connections to known malicious IP addresses, or unexpected outbound traffic.
* System Logs: Suspicious entries in system logs, including failed login attempts, privilege escalations, or unusual system activities.

For DNS Spoofing Attack IOC can be :

* DNS Log Analysis and DNS Traffic Analysis
* File Hash, Suspicious IP Address and anomalous Login Activity

c. Explore and create an Alert for similar attacks in the Future. (5 Marks)

we should create an alert to monitor such type of events when encountered in future.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/5bcaefc5-2076-415f-a376-893712221aee)

* First selecting due to which incident, the attack is generated.
* Select Monitoring tool.
* Create alerts.
* Test the alerts.
* Fine-Tuning the alert.
* Document the alert rules which are crafts.
* Continuous Improvement.

3. Use the given PCAP file to analyze and answer the following questions:

a. Decrypt the traffic by cracking the password using appropriate tools and
techniques. It is a must to mention briefly your method of cracking the
password in the documentation. [HINT: password length – 16, Capital
letter – 2, numerals – 6, It is a repetition of the same word as
[CyberCyber].[6 Marks]

First we have to create a word list with Crunch command

`crunch 8 8 ,@@@@123 -o temp.txt`

then we will make for 16 characters with concatenation command


`sed "s/^\(.\{8\}\)$/\1\1/" temp.txt > final.txt`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/8d05850c-1e3f-4ae6-ae03-295894785aec)


If we directly crack the password using the cap file it will show as unsupported file so we need to change the formate of the file with tcpdump tool 

`tcpdump -r ./midterm.cap -w output.pcap`

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/ef47c455-ef94-4b08-be3a-f3ffd38fbef4)


we have to crack password by using wordlist in aircrack-ng tool 

`aircrack-ng output.pcap -w final.txt`


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/457f0a6a-2081-4121-8ff1-d06f12a84041)


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/a91e95f9-0cdb-429c-a238-ca953dde7255)

Password Cracked: `Cisco123Cisco123`


b. Analyse the decrypted traffic using tools to identify the malicious/suspicious activity recorded in the WLAN. [4 Marks]

Now we have to open Wireshark and add our password in keys to decypt the pcap file


Edit > Preferences > Protocols > IEEE 802.11 > Add Key > wpa-pwd

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/d00fd61a-d96d-40d1-a3a6-854b1fb974bb)


On Analyzing the pcap file, we can get to know that Voip call is made through Skinny Protocol and all details regarding the call are available in this pcap.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/564cf8c2-66d5-4de3-8fc1-94addd517de4)

First Connection is established with Skinny Protocol then Communication is being performed RTP and at last connection is disabled.

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/48e0021d-12a8-4ce7-b507-255b0c924dbc)

We can see the Malformed Packet.




1. Use the arpspoof tool to perform the following attacks [10 Marks]
a. Use ARP packets to perform the DNS spoofing attack. Whatever the
website the user types, it should navigate to
http://testphp.vulnweb.com/login.php as a part of the attack.

Before Arpspoofing the Arp Table of the Victim Machine is,

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/33485b1b-6994-4fa4-8f2f-bd24a626799e)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/0e43d26d-0416-4a3f-836e-e28f125a3a73)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/a6815fdb-e8d9-40e1-b525-a6c4c060984f)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/49c08a79-37a1-4840-881f-881dba1dcfbc)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/ba80f437-f963-4ec8-8449-dd07bcab2969)

Here when a DNS request is made by the victim, the request is transferred to the attacker.
instead of the DNS server or local resolver. By this we can conclude that the DNS is spoofed.

b. Use ICMP Packets to perform only DDOS attacks over the victim.


![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/96932958-70d6-4739-93d7-fc7a451f2167)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/06de4df0-34e4-4a21-9fb0-fba145f13669)

![image](https://github.com/giridharan-6701/Cyber-Security-Lab/assets/94190302/5b7ebae2-b6e9-47d4-8529-6585e56efbf9)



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




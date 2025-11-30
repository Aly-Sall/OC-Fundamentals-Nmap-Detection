🔎 SOC INITIATION PROJECT: ANALYZING THE TRACES OF AN NMAP SCAN
🎯 Objective and Role
Role	Description	Key Skill Developed
Dual-Role	Simulate the attack and then investigate the traces left behind.	360° Vision of Security.
SOC Investigator	Identify the signature of malicious activity within network traffic.	Reading and filtering network packets.
🛠️ Key Kali Tools Used
Tool	Role in the Project	Primary Function
Nmap	The Attacker (The simulation)	Sending network packets to probe a target's ports.
Wireshark	The SOC Analyst (The Investigator)	Capturing and analyzing network traffic in real-time.
🧠 Core Concept: The TCP Handshake
To understand what Wireshark captured, you must understand how two computers establish a connection (via the TCP protocol). This is the Three-Way Handshake:

Step	Packet Sent	Description
1. Request	SYN (Synchronize)	Computer A says: "I want to connect."
2. Response	SYN-ACK (Synchronize-Acknowledge)	Computer B says: "I heard you, go ahead."
3. Confirmation	ACK (Acknowledge)	Computer A says: "Received, the connection is established."
The process is represented as follows:

Client 
SYN
​	
 Server
Client 
SYN, ACK

 Server
Client 
ACK

​	
 Server
🕵️ Analysis of the nmap -sT Scan (Investigator View)
The scan you performed (nmap -sT) is the noisiest and most visible because it performs the full TCP handshake on every port probed, leaving complete traces in the target's logs.

Alert Signature

The traffic captured by Wireshark shows a massive and rapid flood of SYN→SYN-ACK→ACK connections originating from your single IP address to dozens of different ports on the target.

Investigation Filter (Wireshark)

To isolate this evidence in the traffic, the SOC Analyst uses a filter:

ip.src == [Your_Kali_IP_Address] && tcp.flags.syn == 1

(This filter searches for any SYN packet (connection request) originating from the attacker's machine).

SOC Analyst Conclusion

A SIEM would have raised a "Massive Port Scan" alert on your IP address.

The SYN→SYN-ACK→ACK signature across multiple ports indicates an active vulnerability search.

# nmap-network-scanning-project
Network scanning and vulnerability assessment using Nmap
# Network Reconnaissance & Vulnerability Assessment using Nmap

## 📌 Project Overview
This project demonstrates practical network reconnaissance and vulnerability assessment techniques using Nmap in a controlled virtual lab environment. The objective was to identify active hosts, open ports, running services, and understand how different scanning techniques behave and differ in their results.

---

## 🧪 Test Environment
- Attacker Machine: Kali Linux (192.168.10.20)
- Target Machine: Kali Linux (192.168.10.10)
- Virtualisation Platform: Oracle VirtualBox
- Network Type: Internal Network (isolated lab environment)
- IP Configuration: Static IP addressing (no DHCP)

---

## 🔍 Scanning Techniques Used

### 1. TCP Connect Scan (-sT)
- Performs a full TCP three-way handshake
- Reliable but easily detectable
- Identified open ports and services (e.g., SSH on port 22)

### 2. SYN (Stealth) Scan (-sS)
- Sends SYN packets without completing handshake
- Less detectable than TCP Connect scan
- Produced similar results to TCP scan but with stealth advantage

### 3. UDP Scan (-sU)
- Scans UDP services which are connectionless
- Slower and less reliable
- Returned results such as “open|filtered” due to lack of response

### 4. ACK Scan (-sA)
- Used to determine firewall filtering behaviour
- Does not identify open ports
- Indicated that no active firewall filtering was present

---

## 📊 Key Findings
- Only port 22 (SSH) was detected as open on the target system
- TCP and SYN scans produced similar results due to limited services running
- UDP scan showed uncertainty due to protocol limitations
- ACK scan confirmed absence of firewall filtering

---

## 🔐 Security Insights
- Open ports increase the attack surface of a system
- Service detection helps identify potential vulnerabilities
- Lack of firewall rules increases exposure to network threats
- Different scan types provide different perspectives of system security

---

## 📁 Project Files
- Full Report: `Nmap_Network_Scanning_Vulnerability_Assessment_Report.pdf`


---

## 📚 References
- Nmap Project (2026) *Nmap Reference Guide*. https://nmap.org/docs.html  
- Lyon, G.F. (2009) *Nmap Network Scanning*. https://nmap.org/book/  
- TechTarget (2024) *Network Scanning Definition*. https://www.techtarget.com/searchsecurity/definition/network-scanning  

---

## 🚀 Learning Outcomes
- Understanding of multiple Nmap scanning techniques
- Practical experience in network reconnaissance
- Ability to analyse scan outputs and compare results
- Improved documentation of cybersecurity findings

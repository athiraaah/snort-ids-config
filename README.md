# Snort IDS Configuration & Alert Monitoring

##  Overview
This project demonstrates the installation, configuration, and testing of **Snort Intrusion Detection System (IDS)** to detect malicious network activities using custom rules.

##  Objectives
- Install and configure Snort IDS
- Create custom detection rules
- Monitor and analyze network traffic
- Generate alerts for suspicious activities

##  Tools & Technologies
- Snort IDS
- Kali Linux / Ubuntu
- TCP/IP Networking
- ICMP, HTTP, FTP protocols

## 🏗 Architecture
![Snort Architecture](architecture/snort-network-diagram.png)

## ⚙ Configuration Steps
1. Install Snort
2. Configure `snort.conf`
3. Add custom rules in `local.rules`
4. Run Snort in IDS mode
5. Trigger attacks and analyze alerts

##  Sample Custom Rule
```bash
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)


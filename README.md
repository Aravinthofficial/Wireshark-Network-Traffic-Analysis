# Wireshark-Network-Traffic-Analysis# Wireshark Network Traffic Analysis Project

## 📌 Project Title
**Network Traffic Analysis using Wireshark**

---

## 👨‍💻 Author Information

**Name:** Your Name  
**Role:** Cybersecurity Student / Beginner  
**Project Type:** Network Security & Packet Analysis  

---

## 📖 Introduction

Wireshark is an open-source network packet analyzer used to capture and inspect network traffic in real time. It helps cybersecurity professionals, network administrators, and SOC analysts understand how communication occurs between devices over a network.

This project focuses on analyzing different network protocols using Wireshark and understanding real-world network communication.

---

## 🎯 Project Objective

The objective of this project is to:

- Understand packet capturing
- Analyze network communication
- Learn protocol behavior
- Monitor DNS traffic
- Understand TCP 3-way handshake
- Analyze HTTP/HTTPS traffic
- Perform ICMP traffic analysis
- Learn packet filtering techniques

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Wireshark | Packet Capturing & Analysis |
| Kali Linux / Ubuntu | Operating Environment |
| Web Browser | Traffic Generation |
| Terminal | Ping Testing |

---

## 🌐 Technologies Used

- Networking Fundamentals
- TCP/IP Protocol Suite
- DNS
- HTTP
- HTTPS
- TCP
- UDP
- ICMP
- Packet Analysis

---

## 🏗️ Project Architecture

```text
+----------------------+
|      User System     |
+----------------------+
            |
            v
+----------------------+
| Internet Traffic     |
+----------------------+
            |
            v
+----------------------+
| Wireshark Capture    |
+----------------------+
            |
            v
+----------------------+
| Packet Analysis      |
+----------------------+
```

---

## 📦 Installation Procedure

### Install Wireshark in Ubuntu/Kali Linux

```bash
sudo apt update
sudo apt install wireshark -y
```

### Verify Installation

```bash
wireshark --version
```

---

## 🚀 Project Implementation

### Step 1: Open Wireshark

Launch Wireshark application.

```bash
wireshark
```

---

### Step 2: Select Network Interface

Choose active interface:

- `eth0` → Ethernet
- `wlan0` → WiFi
- `lo` → Loopback

Click **Start Capturing Packets**.

---

### Step 3: Generate Network Traffic

Perform activities:

- Open Google
- Visit websites
- Watch YouTube
- Ping domains
- Download files

Example:

```bash
ping google.com
```

---

## 🔍 Protocol Analysis

### 1. DNS Analysis

#### Purpose
DNS converts domain names into IP addresses.

#### Filter

```text
dns
```

#### Observation

- Query Request
- DNS Response
- Resolved IP Address

Example:

```text
google.com → 142.xx.xx.xx
```

---

### 2. TCP Analysis

#### Purpose
TCP ensures reliable communication.

#### Filter

```text
tcp
```

### TCP 3-Way Handshake

```text
SYN
SYN ACK
ACK
```

#### Analysis

- Source Port
- Destination Port
- Session Establishment

---

### 3. HTTP Analysis

#### Purpose
HTTP transfers website data.

#### Filter

```text
http
```

#### Observation

- GET Request
- POST Request
- HTTP Response Code
- Website Host

---

### 4. HTTPS / TLS Analysis

#### Purpose
Secure encrypted communication.

#### Filter

```text
tls
```

#### Observation

- TLS Handshake
- Certificate Information
- Secure Traffic

---

### 5. ICMP Analysis

#### Purpose
Connectivity testing.

#### Generate Traffic

```bash
ping google.com
```

#### Filter

```text
icmp
```

#### Observation

- Echo Request
- Echo Reply

---

### 6. UDP Analysis

#### Purpose
Connectionless communication.

#### Filter

```text
udp
```

#### Observation

- DNS Traffic
- Streaming Packets

---

## 🎯 Important Wireshark Filters

### DNS

```text
dns
```

### TCP

```text
tcp
```

### UDP

```text
udp
```

### HTTP

```text
http
```

### HTTPS/TLS

```text
tls
```

### ICMP

```text
icmp
```

### Specific IP

```text
ip.addr == 192.168.1.1
```

### Specific Port

```text
tcp.port == 80
```

---

## 📊 Observations

During packet analysis, the following information was identified:

- Source IP Address
- Destination IP Address
- Packet Size
- Protocol Type
- Communication Flow
- Request and Response Packets

---

## ⚠️ Challenges Faced

- Large number of packets
- Packet filtering difficulty
- Understanding TCP handshake
- HTTPS encrypted traffic visibility

---

## ✅ Results

Successfully captured and analyzed:

- DNS packets
- TCP communication
- HTTP traffic
- HTTPS encrypted traffic
- ICMP packets
- UDP traffic

The project improved practical knowledge of packet analysis and network monitoring using Wireshark.

---

## 🧠 Skills Gained

- Packet Inspection
- Traffic Analysis
- Wireshark Filters
- Network Troubleshooting
- Protocol Identification
- SOC Monitoring Basics
- Cybersecurity Fundamentals

---

## 🔐 Security Importance

Wireshark helps identify:

- Suspicious traffic
- Network attacks
- Malicious communication
- Unauthorized access attempts

It is widely used in:

- SOC Operations
- Network Security
- Incident Response
- Threat Hunting

---

## 🚀 Future Enhancements

Future improvements for this project include:

- Malware Traffic Analysis
- FTP Packet Analysis
- Network Attack Detection
- SOC Log Correlation
- Intrusion Detection Practice

---

## 📌 Conclusion

This project provided hands-on experience in network traffic analysis using Wireshark. Different protocols such as DNS, TCP, HTTP, HTTPS, ICMP, and UDP were analyzed to understand how devices communicate over a network.

The project enhanced packet analysis skills, troubleshooting knowledge, and cybersecurity fundamentals useful for SOC and network security roles.

---

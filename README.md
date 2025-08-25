# Network Intrusion Detection System (NIDS) using Suricata

## Overview / Abstract
This project implements a Network Intrusion Detection System using Suricata on Kali Linux. It is designed to detect common network attacks such as scans, brute force, and HTTP anomalies, generating real-time alerts. The system leverages community and custom rules, logs in EVE JSON format, and integrates with tools like ELK stack for visualization. IPS mode is configured for active blocking of suspicious traffic.

## Features
- Real-time network traffic inspection
- Detection of multiple attack types using community and custom rules
- EVE JSON logging for easy integration with SIEM and dashboards
- IPS mode support for traffic blocking
- Performance tuning for reliability
- Automated rule updates
- User-friendly log monitoring and alert generation

## Architecture / Workflow

  +-----------------+
  |   Network       |
  |   Traffic       |
  +--------+--------+
           |
           v
  +--------+--------+
  |    Suricata     |
  |  IDS / IPS on   |
  |    Kali Linux   |
  +--------+--------+
           |
           v
 +---------+---------+
 | Log Storage & ELK |
 |  (Filebeat, ES,   |
 |   Logstash, Kibana)|
 +-------------------+


## Prerequisites

- **Operating System:** Kali Linux (or Debian-based)
- **Tools:**
  - Suricata (latest stable)
  - Git
- **Network:**
  - Network interface (e.g. eth0) configured and accessible
- **Software:**
  - Optional ELK stack for advanced log visualization
- **Access:**
  - Root or sudo privileges on the system
- **Other:**
  - Internet connection for rule updates and package installation

---

## Installation & Usage
## Usage Instructions

### 1. Clone the GitHub Repository  
Open your terminal and run the following commands to clone the project repository and navigate into it:

git clone https://github.com/yourusername/Suricata-NIDS-Project.git
cd Suricata-NIDS-Project

text

This will download the entire project to your local machine.

---

### 2. Install Suricata (If Not Already Installed)  
Ensure Suricata is installed by running:

sudo apt update
sudo apt install suricata -y

text

---

### 3. Run Suricata with Project Configuration and Rules  
Launch Suricata using the configuration file included in this project folder:

sudo suricata -c $(pwd)/suricata.yaml -i eth0

text

**Note:** Replace `eth0` with your actual network interface name (use `ip a` to check your interfaces). The `$(pwd)/suricata.yaml` tells Suricata to use the configuration file from this cloned directory.

---

### 4. Monitor Alerts and Logs  
Monitor Suricata alerts and logs live with:

sudo tail -f /var/log/suricata/fast.log

text

Or, for JSON formatted logs:

sudo tail -f /var/log/suricata/eve.json

text

---

### 5. Generate Test Traffic  
You can generate custom test traffic or use network scanning tools to trigger alerts and validate detection.

---

## Summary for Users  
- Clone the project repository from GitHub  
- Install Suricata if not already installed  
- Run Suricata with the project’s configuration and monitoring rules  
- Monitor alerts and logs in real-time  
- Generate test traffic to confirm detection  

---

Feel free to customize and expand this section in your README.md to make it user-friendly for your project visitors.


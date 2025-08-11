# wazuh_siem_setup_in_ubuntu

## Overview
This repository provides scripts and instructions to deploy a **full Wazuh SIEM stack** on Ubuntu Linux.  
It includes:
- **Wazuh Manager** – Core component for log analysis, alerting, and threat detection.
- **Wazuh Indexer** – Stores and indexes alerts/logs for fast searching.
- **Wazuh Dashboard** – Web interface for visualization and management.
- **Wazuh Agent** – Installed on Ubuntu endpoints to forward logs to the SIEM.

---

## 📦 Requirements
- Ubuntu 20.04 or later (server or VM)
- At least **4 GB RAM** and **2 vCPUs** for a small lab
- Sudo privileges
- Internet access to download Wazuh components

---

## 🚀 Installation

1)Install Wazuh All-in-One
Run the official installer:
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash wazuh-install.sh -a

This script will:
Install Wazuh Manager
Install Wazuh Indexer
Install Wazuh Dashboard
Configure them automatically
The script will print the admin username and password at the end — save them.


2)Find your VM IP:
ip a

3)Go to your web browser and type: https://*your ip address*

4)Login with your credentials


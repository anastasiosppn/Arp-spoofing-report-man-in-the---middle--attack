# ARP Spoofing & Man-in-the-Middle (MitM) Lab

## Project Overview
This repository contains the comprehensive report and implementation details for **Lab Exercise 1: ARP Poisoning**, conducted for the **Network Security** course at the Athens University of Economics and Business (AUEB). 

The objective of this lab is to deploy a controlled virtual network topology, execute a Man-in-the-Middle (MitM) attack via ARP Cache Poisoning, and visually document/validate the traffic interception process.

---

## Network Topology & Environment
The lab environment was built using virtualization software with a custom NAT Network configuration to simulate a real-world network attack vector:

* **Attacker Machine:** Kali Linux (equipped with `arpspoof`, `urlsnarf`, and `Wireshark`)
* **Victim Machine:** Ubuntu/Xubuntu
* **Gateway/Router:** Virtual Router (Host OS)

### IP & MAC Address Infrastructure
| Machine | IP Address | MAC Address |
| :--- | :--- | :--- |
| **Attacker (Kali)** | 192.168.1.10 | 08:00:27:44:F9:12 |
| **Victim (Ubuntu)** | 192.168.1.11 | 08:00:27:57:29:69 |
| **Default Gateway** | 192.168.1.1  | Auto-assigned |

---

##  Step-by-Step Lab Execution Commands

### 1. Enable IP Forwarding on Attacker

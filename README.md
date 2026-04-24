# Cisco Network Security: Mitigating ARP Spoofing Attacks

![Lab Topology](./image_875c32.png) 

## 📌 Overview
This project demonstrates a real-world simulation of a **Man-in-the-Middle (MITM)** attack via **ARP Spoofing** and the implementation of robust Layer-2 defense mechanisms on Cisco switches. The lab was designed and tested within the **GNS3** environment using **Kali Linux** as the attack vector.

## 🛠️ Technologies Used
* **Simulator:** GNS3
* **OS:** Cisco IOS (IOU), Kali Linux, VPCS
* **Attack Tool:** Ettercap 0.8.2
* **Defense Mechanisms:** * DHCP Snooping
    * Dynamic ARP Inspection (DAI)

## 🚀 Key Features
- **Attack Phase:** Execution of ARP cache poisoning to intercept traffic between a host (PC1) and the gateway (R1).
- **Defense Phase:** Configuration of a "Trust/Untrust" model on the switch to validate ARP packets.
- **Verification:** Real-time monitoring of switch Syslogs to confirm the dropping of malicious ARP frames.

## 📂 Project Structure
* `/images`: Contains lab topology and verification screenshots.
* `ARP_Spoofing_Mitigation_Report.pdf`: **[View Full Technical Report](./ARP_Spoofing_Mitigation_Report.pdf)** (Detailed step-by-step documentation).

## 📊 Results
Successfully mitigated the attack. The switch (IOU1) effectively identified invalid IP-to-MAC mappings and logged `%SW_DAI-4-DHCP_SNOOPING_DENY` events, preventing any unauthorized traffic interception.

## 👨‍💻 Acknowledgment
Special thanks to **Eng. Abeer Hosni** for the excellent CCNA foundational training that made this practical implementation possible.

---
*Developed as part of a Cybersecurity learning journey.*

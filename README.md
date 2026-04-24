# 🛡️ Cisco Network Security: ARP Spoofing Mitigation
**Practical Lab: Man-in-the-Middle (MITM) Attack & Defense (DAI/DHCP Snooping)**

![Cisco](https://img.shields.io/badge/Vendor-Cisco-005A9C?logo=cisco&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 🌐 Network Topology
> **"Visualizing the threat and the defense."**

![Lab Topology](./Screenshot%202026-04-24%20202119.png)

---

## 📖 Overview
This repository contains a full technical simulation of an **ARP Cache Poisoning** attack within a virtualized enterprise environment (**GNS3**). The project demonstrates how to effectively secure Layer-2 networks against intercepting/sniffing attacks using industry-standard Cisco security features.

### 🧪 The Lab Environment
| Component | Device / Tool | Role |
| :--- | :--- | :--- |
| **Attacker** | Kali Linux (Ettercap 0.8.2) | Man-in-the-Middle Host |
| **Victim** | VPCS (PC1) | Target Host |
| **Switch** | Cisco IOU (L2) | Security Enforcement Point |
| **Gateway** | Cisco Router (R1) | Trusted Uplink / DHCP Server |

---

## ⚔️ Attack Phase
Using **Ettercap**, the attacker broadcasted forged ARP replies to associate their MAC address with the gateway's IP. 
* **Impact:** Traffic was redirected through the Kali VM, allowing for packet sniffing and sensitive data interception.

---

## 🛡️ Defense & Hardening
To neutralize the attack, the following protocols were enforced on **IOU1**:

1.  **DHCP Snooping:** Created a secure binding table of legitimate IP/MAC/Port mappings.
2.  **Dynamic ARP Inspection (DAI):** Intercepted all ARP packets on untrusted ports and validated them against the DHCP Snooping database.

### 📜 Key Configuration Snippet
```bash
! Enable Global Security
ip dhcp snooping
ip dhcp snooping vlan 1

! Interface Hardening
interface ethernet 0/0
 ip dhcp snooping trust
 ip arp inspection trust

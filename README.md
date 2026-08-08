# pfSense-Based Network Security Lab for DoS Attack Simulation and Mitigation

A hands-on network security lab that simulates real-world attack-and-defense scenarios using **pfSense** as a perimeter firewall, **Kali Linux** as the attacker, and a virtual **victim machine** on the internal network. The lab demonstrates how a Denial-of-Service (DoS) attack launched with `hping3` impacts an unprotected system, and how properly configured firewall rules can detect and mitigate that traffic.

> Mini Project — CCS7102, School of Computer Science and Engineering, Presidency University

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Lab Setup](#lab-setup)
  - [1. Network Topology](#1-network-topology)
  - [2. Install and Configure pfSense](#2-install-and-configure-pfsense)
  - [3. Set Up the Attacker (Kali Linux)](#3-set-up-the-attacker-kali-linux)
  - [4. Set Up the Victim Machine](#4-set-up-the-victim-machine)
- [Running the DoS Attack](#running-the-dos-attack)
- [Monitoring & Traffic Analysis](#monitoring--traffic-analysis)
- [Mitigation: Firewall Rules](#mitigation-firewall-rules)
- [Results](#results)
- [Project Timeline](#project-timeline)
- [Repository Structure](#repository-structure)
- [References](#references)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Problem Statement

Modern organizations face increasing threats from network-based attacks such as Denial-of-Service (DoS), unauthorized access, and malicious traffic infiltration. Without proper perimeter defenses, internal systems remain exposed to attackers originating from external networks.

This project builds a network security lab using a firewall solution to simulate real-world attack and defense scenarios. A **pfSense** firewall separates external and internal networks, **Kali Linux** simulates an attacker, and a victim system hosted on the internal network is protected behind the firewall. A DoS attack is launched using `hping3`, traffic is analyzed with monitoring tools, and firewall rules are configured to mitigate the attack.

## Architecture

```
 EXTERNAL NETWORK (WAN)                              INTERNAL NETWORK (LAN)
┌─────────────────────┐        ┌───────────────┐        ┌─────────────────────┐
│     Kali Linux       │  WAN   │   pfSense      │  LAN   │    Victim System     │
│    (Attacker VM)     ├───────►│   Firewall     ├───────►│  (Metasploitable2 /  │
│  hping3 packet crafting│      │ NAT + Stateful │        │  Windows / Ubuntu)   │
└─────────────────────┘        │    Rules       │        └─────────────────────┘
                                 └───────┬───────┘
                                         │ mirror / logs
                                         ▼
                                ┌─────────────────────┐
                                │  Traffic Monitoring  │
                                │ Wireshark + pfSense   │
                                │   Traffic Graph      │
                                └─────────────────────┘
```

- **WAN interface** — connects the attacker (Kali Linux) to the untrusted side of the firewall
- **LAN interface** — connects the victim machine on the trusted internal network
- **pfSense** — enforces NAT and stateful firewall rules, and can be extended with a DMZ segment
- **Monitoring** — traffic is mirrored/logged for analysis before and after mitigation rules are applied

## Tech Stack

| Component | Purpose |
|---|---|
| **pfSense** (Community Edition) | Open-source firewall/router — perimeter defense, NAT, stateful rules |
| **Kali Linux** | Attacker VM used to craft and launch the DoS attack |
| **Victim Machine** (Metasploitable2 / Windows 10 / Ubuntu Server) | Target system on the internal LAN |
| **Oracle VirtualBox / VMware Workstation** | Virtualization platform hosting all lab VMs |
| **hping3** | Command-line packet-crafting tool used to generate SYN/ICMP flood traffic |
| **Wireshark** | Packet capture and traffic analysis |
| **pfSense Traffic Graph / System Logs** | Real-time firewall-side traffic and rule-hit visibility |
| **Snort / pfBlockerNG** *(optional)* | IDS/IPS extension for deeper detection and blocklisting |

## Prerequisites

**Software**
- pfSense CE ISO (latest stable release)
- Kali Linux ISO (2024.x or later)
- Victim OS image: Metasploitable2 / Windows 10 / Ubuntu Server
- Oracle VirtualBox 7.x or VMware Workstation
- Wireshark

**Hardware**
- Host PC: Intel i5/i7 or equivalent (virtualization-capable CPU, VT-x/AMD-V enabled)
- Minimum 8 GB RAM (16 GB recommended for 3+ concurrent VMs)
- 100+ GB free disk space
- Minimum 2 virtual network adapters for pfSense (WAN + LAN), extendable to a third (DMZ)
- Stable internet connection for ISO downloads and package updates

## Lab Setup

### 1. Network Topology

Create three virtual networks in your hypervisor:

| Network | Type | Connected VMs |
|---|---|---|
| WAN | NAT / Bridged | pfSense (WAN interface), Kali Linux |
| LAN | Internal / Host-only | pfSense (LAN interface), Victim machine |
| *(optional)* DMZ | Internal | pfSense (OPT interface), exposed services |

### 2. Install and Configure pfSense

1. Create a VM with **2 network adapters** and boot from the pfSense ISO.
2. Assign the first adapter to **WAN** and the second to **LAN** during the setup wizard.
3. Complete installation, reboot, and access the web GUI from a LAN-connected client at `https://<pfSense-LAN-IP>`.
4. Under **Interfaces**, confirm WAN and LAN are correctly assigned.
5. Under **Firewall > NAT**, verify outbound NAT is enabled for LAN → WAN.
6. Leave default firewall rules in place for now (they will be tightened in the [Mitigation](#mitigation-firewall-rules) step).

### 3. Set Up the Attacker (Kali Linux)

1. Create a Kali Linux VM with its network adapter connected to the **WAN** network.
2. Confirm connectivity to the pfSense WAN interface:
   ```bash
   ping <pfSense-WAN-IP>
   ```
3. Confirm `hping3` is installed (it ships with Kali by default):
   ```bash
   hping3 --version
   ```

### 4. Set Up the Victim Machine

1. Create the victim VM with its network adapter connected to the **LAN** network.
2. Assign it a static IP (or use pfSense DHCP) within the LAN subnet.
3. Install Wireshark on the victim (or on a LAN-connected monitoring host) for packet capture.

## Running the DoS Attack

From the Kali Linux attacker VM, run a SYN flood against the victim's IP through the firewall:

```bash
sudo hping3 -S -p 80 --flood --rand-source <victim-LAN-IP>
```

| Flag | Meaning |
|---|---|
| `-S` | Send TCP SYN packets |
| `-p 80` | Target port (adjust as needed) |
| `--flood` | Send packets as fast as possible, without waiting for replies |
| `--rand-source` | Spoof random source IP addresses |

An ICMP flood variant can also be run for comparison:

```bash
sudo hping3 --icmp --flood <victim-LAN-IP>
```

> Run attacks only against machines and networks you own or have explicit authorization to test.

## Monitoring & Traffic Analysis

- **On the victim / LAN monitor:** open Wireshark and capture on the LAN interface while the attack runs. Look for the spike in SYN or ICMP packets and observe CPU/connection-table load on the victim.
- **On pfSense:** go to **Status > Traffic Graph** to visualize the real-time bandwidth spike, and **Status > System Logs > Firewall** to see which rules are being matched.
- Record baseline (pre-attack) traffic and attack-time traffic for comparison in your report.

## Mitigation: Firewall Rules

Once the attack's impact is observed, apply firewall rules on pfSense to detect and drop the malicious traffic:

1. **Firewall > Rules > WAN** — add a rule to block or rate-limit excessive SYN traffic from a single source.
2. Use pfSense's built-in **Rate limiting / `pf` state-table** thresholds (Firewall > Rules > Advanced Options) to cap new connections per source IP.
3. *(Optional)* Install **Snort** or **pfBlockerNG** as a package for signature-based DoS detection and automatic blocklisting.
4. Re-run the same `hping3` attack and confirm in the Traffic Graph / logs that the malicious traffic is now being dropped, while legitimate traffic to the victim still passes.

## Results

Document, with screenshots, the following before/after comparison:

- Wireshark capture: unfiltered flood vs. filtered traffic after rules are applied
- pfSense Traffic Graph: bandwidth spike vs. post-mitigation baseline
- pfSense firewall logs showing blocked packet counts
- Victim system resource usage (CPU/connections) during attack vs. after mitigation

## Project Timeline

| Week | Task |
|---|---|
| 1 | Literature review & requirement analysis |
| 1–2 | Lab setup: VirtualBox, pfSense, Kali, victim VM |
| 2 | Network configuration (WAN/LAN, IP addressing, NAT) |
| 3 | Firewall rule design & hardening |
| 4 | DoS attack simulation using hping3 |
| 4–5 | Traffic monitoring & analysis (Wireshark / pfSense) |
| 5 | Mitigation testing & rule refinement |
| 6 | Documentation & final presentation |

## Repository Structure

```
.
├── README.md
├── docs/
│   ├── network-diagram.png
│   └── gantt-chart.png
├── screenshots/
│   ├── attack-traffic-wireshark.png
│   ├── pfsense-traffic-graph.png
│   └── mitigation-firewall-logs.png
└── configs/
    └── pfsense-rules-export.xml
```

*(Adjust to match your actual repo contents.)*

## References

1. T. Dias et al., "Network Simulation with Complex Cyber-Attack Scenarios," arXiv preprint arXiv:2412.01421, 2024.
2. C.-H. Yang, J.-P. Wu, F.-Y. Lee, T.-Y. Lin, and M.-H. Tsai, "Detection and Mitigation of SYN Flooding Attacks through SYN/ACK Packets and Black/White Lists," *Sensors*, vol. 23, no. 8, p. 3817, 2023.
3. M. E. Manna and A. Amphawan, "Review of SYN-Flooding Attack Detection Mechanism," *International Journal on Computer Science and Engineering*, 2012.
4. Netgate Corporation, "pfSense Documentation." [Online]. Available: https://docs.netgate.com/pfsense/en/latest/
5. Offensive Security, "Kali Linux Official Documentation." [Online]. Available: https://www.kali.org/docs/
6. "hping3 – Active Network Security Tool." [Online]. Available: http://www.hping.org/hping3.html

## Disclaimer

This project is for **educational and research purposes only**, built entirely within an isolated virtual lab. Do not run any of these attack techniques against systems or networks you do not own or do not have explicit written authorization to test. Unauthorized use is illegal.

## License

This project is released under the [MIT License](LICENSE) unless otherwise noted.

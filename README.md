# Wireshark Network Traffic Analysis - Task 5

## Objective
The goal of this task was to capture live network packets and analyze them to identify different protocols and types of network traffic using Wireshark.

---

## Tools Used
- **Wireshark** (Free & Open Source Network Protocol Analyzer)

---

## Task Steps
1. Installed and launched Wireshark.
2. Selected the active network interface and started capturing packets.
3. Generated network traffic by browsing websites and performing basic network operations.
4. Stopped the capture after approximately one minute.
5. Filtered packets by protocol (e.g., `http`, `dns`, `tcp`).
6. Identified multiple protocols from the captured data.
7. Saved the capture file as a `.pcap`.
8. Created a detailed analysis report.

---

## Protocols Identified
- **DNS** – Domain Name System lookups for resolving domain names.
- **TCP** – Transmission Control Protocol for reliable communication.
- **HTTP** – HyperText Transfer Protocol for web traffic.
- **SSDP** – Simple Service Discovery Protocol for network device discovery.
- **ICMPv6** – Internet Control Message Protocol for IPv6 network diagnostics.
- **UDP** – User Datagram Protocol for lightweight, connectionless communication.

---

## Repository Structure
Wireshark-Network-Traffic-Analysis/
│
├── captures/
│ └── task-5.pcap
│
├── report/
│ └── Task5_Wireshark_Report.md
│
└── README.md

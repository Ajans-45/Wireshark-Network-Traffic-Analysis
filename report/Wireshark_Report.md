# Task 5 - Wireshark Network Traffic Analysis Report

## 1. Objective
To capture and analyze network traffic in order to identify and understand the behavior of various protocols.

---

## 2. Summary of Findings
The captured data contains multiple network protocols, each serving different functions in communication. Below are the protocols identified and their roles:

1. **DNS (Domain Name System)**
   - Function: Resolves domain names to IP addresses.
   - Observations: Queries and responses for domain lookups were recorded.

2. **TCP (Transmission Control Protocol)**
   - Function: Ensures reliable, ordered, and error-checked delivery of data.
   - Observations: TCP three-way handshakes and data transfers were seen between client and server.

3. **HTTP (HyperText Transfer Protocol)**
   - Function: Facilitates communication between web browsers and servers.
   - Observations: GET requests for website resources were captured.

4. **SSDP (Simple Service Discovery Protocol)**
   - Function: Used for discovering network services and devices.
   - Observations: Multicast discovery packets were present in the capture.

5. **ICMPv6 (Internet Control Message Protocol for IPv6)**
   - Function: Used for diagnostic functions and error reporting in IPv6.
   - Observations: Neighbor Solicitation and Neighbor Advertisement messages were detected.

6. **UDP (User Datagram Protocol)**
   - Function: Provides fast, connectionless data transfer.
   - Observations: Seen in combination with DNS and SSDP traffic.

---

## 3. Notable Packet Examples
- **DNS:** Query for a website’s A record and the corresponding response.
- **TCP:** SYN, SYN-ACK, ACK sequence for connection establishment.
- **HTTP:** GET request for `/index.html` and the server’s `200 OK` response.
- **SSDP:** NOTIFY and M-SEARCH messages used for device/service discovery.
- **ICMPv6:** Neighbor Solicitation packet to determine link-layer address.
- **UDP:** DNS queries and SSDP packets transmitted over UDP.

---

## 4. Conclusion
This analysis demonstrated the ability to capture and interpret live network data. The capture included a variety of protocols from application, transport, and network layers, showcasing the interaction between different components of network communication.

---

**Analyst:** [S.AJANS]  
**Date:** [11-08-2025]

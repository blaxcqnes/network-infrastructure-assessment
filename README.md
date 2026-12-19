# **Network Infrastructure Assessment**

## **Project Overview**

A virtualized network segmentation and firewall hardening lab built on a Manjaro Linux host. The project isolates a client/attacker segment from a self-hosted cloud server segment using a three-interface pfSense firewall, enforces service-specific routing policies, and verifies enforcement through active scanning and log inspection.

## Repository Structure

```text
network-infrastructure-assessment/
│
├── documentation/
│   ├── screenshots/
│   └── firewall-rules.md
│
├── logs/
│   └── pfsense_filter.log
│
├── scans/
│   └── nmap-validation.txt
│
└── README.md
```

## Architecture & Virtual Machines

| Component | Role | Purpose |
|---|---|---|
| Manjaro Linux | Host Machine | Runs the hypervisor and hosts the virtualized lab environment. |
| pfSense | Firewall / Router | Connects and routes across three interfaces (WAN, LAN/Segment A, OPT1/Segment B) and enforces ACLs. |
| Kali Linux | Segment A (Client / Tester) | Simulates client access and runs Nmap scans to validate reachability and filtering. |
| Ubuntu (OwnCloud) | Segment B (Server) | Hosts the OwnCloud service behind restricted inter-network policies. |

## Key Objectives Implemented

- Network Segmentation: Built two isolated network segments to separate client/testing traffic from server workloads.
- Multi-Interface Routing: Configured pfSense with three interfaces to route approved traffic between distinct subnets.
- Access Control & Least Privilege: Blocked unauthorized lateral/inter-network traffic while permitting only required service-specific ports (e.g., HTTP/HTTPS for OwnCloud).
- Validation & Auditing: Verified rule enforcement with Nmap scans and reviewed pfSense firewall logs to confirm allowed vs. dropped packets.

## Tasks Along With screenshots

### 1) Firewall Rule Assessment
Traffics that are permitted and restrict access to a specific service - 2.23.245.166 (NDTV)
![Firewall Rule Assessment](screenshots/01_firewall-rules-assessment.png)


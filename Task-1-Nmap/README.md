# Task 1: Basic Network Scanning with Nmap

## Oasis Infobyte Cyber Security Internship

### Project Overview

This project demonstrates basic network reconnaissance using Nmap on an Ubuntu Linux virtual machine.

The objective is to identify active hosts, discover open ports, and detect running services and their versions.

### Tools Used

- Ubuntu 26.04.1 LTS
- Nmap 7.993
- Oracle VirtualBox

### Practical Activities

| Activity | Nmap Command |
|---|---|
| Basic port scanning | `nmap 127.0.0.1` |
| Service detection | `nmap -sV 127.0.0.1` |
| Network host discovery | `nmap -sn 192.168.56.0/24` |
| Host port scanning | `nmap 192.168.56.100` |

### Key Findings

- Identified two open TCP ports on the Ubuntu machine.
- Detected Apache HTTP Server 2.4.66 on port 80.
- Detected CUPS 2.4 on port 631.
- Discovered two active hosts on the VirtualBox Host-Only network.
- Found all 1,000 scanned TCP ports closed on the other scanned host.

### Project Structure

```text
Task-1-Nmap/
├── README.md
├── report.md
├── screenshots/
└── results/
    ├── basic_scan.txt
    ├── service_scan.txt
    ├── host_discovery.txt
    └── host_port_scan.txt
```

### Results and Documentation

Detailed methodology and observations are available in `report.md`.

Raw Nmap scan outputs are available in the `results/` directory.

Screenshots of the practical execution are available in the `screenshots/` directory.

### Learning Outcomes

- Understanding network reconnaissance.
- Identifying open and closed ports.
- Detecting running services and versions.
- Discovering active network hosts.
- Recording and documenting network scan results.

### Disclaimer

All scanning activities were performed in a local lab environment using localhost and the VirtualBox Host-Only network. Scanning should only be performed on systems for which permission has been granted.

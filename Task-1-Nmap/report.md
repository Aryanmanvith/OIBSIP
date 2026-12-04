# Task 1: Basic Network Scanning with Nmap

**Internship:** Oasis Infobyte – Cyber Security  
**Task:** Basic Network Scanning with Nmap  
**Date:** 4 December 2026  
**Operating System:** Ubuntu 26.04.1 LTS  
**Nmap Version:** 7.993

## 1. Objective

The objective of this task is to understand basic network scanning using Nmap, identify active devices on a network, discover open ports and detect the services and versions running on a target system.

## 2. Tools and Environment

- Ubuntu Linux 26.04.1 LTS
- Nmap 7.993
- Oracle VirtualBox
- Terminal

## 3. Methodology

The following scanning activities were performed:

### 3.1 Localhost Port Scanning

Command:

`nmap 127.0.0.1`

Purpose: To identify commonly scanned TCP ports on the local Ubuntu machine.

**Observation:**
- Port 80/tcp – Open (HTTP)
- Port 631/tcp – Open (IPP)
- 998 ports were reported closed.

### 3.2 Service and Version Detection

Command:

`nmap -sV 127.0.0.1`

Purpose: To identify the applications and versions associated with the discovered open ports.

**Observation:**
- Port 80 – Apache HTTP Server 2.4.66 (Ubuntu)
- Port 631 – CUPS 2.4

### 3.3 Network Host Discovery

Command:

`nmap -sn 192.168.56.0/24`

Purpose: To identify active devices on the VirtualBox Host-Only network without performing a port scan.

**Observation:**

Two active hosts were discovered:

- 192.168.56.100
- 192.168.56.101 (aryan-VirtualBox.local)

A total of 256 IP addresses were checked.

### 3.4 Host Port Scanning

Command:

`nmap 192.168.56.100`

Purpose: To examine the default 1,000 commonly scanned TCP ports on the discovered host.

**Observation:**
- Host status: Up
- Ports scanned: 1,000
- Open ports: 0
- Closed ports: 1,000

## 4. Results Summary

| Activity | Result |
|---|---|
| Localhost scanning | 2 open TCP ports |
| Service detection | Apache and CUPS identified |
| Host discovery | 2 active devices |
| Host port scanning | 1,000 closed TCP ports |

## 5. Conclusion

The practical successfully demonstrated the basic functionality of Nmap for network reconnaissance.

The scan identified open ports on the Ubuntu machine, detected the associated services and versions, discovered active hosts on the VirtualBox Host-Only network and examined the default TCP ports of another host.

This exercise improved my understanding of network discovery, port scanning and service identification.

## 6. Evidence

The terminal screenshot containing the Nmap commands, scan outputs and saved result files is included in the screenshots directory.

The individual scan results are stored in the results directory:

- basic_scan.txt
- service_scan.txt
- host_discovery.txt
- host_port_scan.txt


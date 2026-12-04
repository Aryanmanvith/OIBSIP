# Task 2: Basic Firewall Configuration with UFW

## 1. Objective

To configure and test a firewall using Uncomplicated Firewall (UFW) on Ubuntu Linux. The objective is to control incoming and outgoing network traffic using firewall rules and demonstrate how to allow and block connections.

## 2. Introduction

UFW (Uncomplicated Firewall) is a command-line firewall management tool available in Ubuntu. It provides a simple way to manage network traffic using rules.

A firewall helps protect a system by controlling which network connections are permitted or denied.

## 3. System Environment

- Operating System: Ubuntu 26.04.1 LTS
- Virtualization: Oracle VirtualBox
- Firewall Tool: UFW 0.36.2
- Test Server: Python HTTP Server
- Test Port: TCP 8080
- Host-Only IP Address: 192.168.56.101

## 4. Initial Firewall Inspection

The following commands were used:

```bash
sudo ufw status verbose
ufw version
sudo ufw status numbered
```

Initial observations:

- UFW was installed.
- Firewall status was inactive.
- No existing UFW rules were configured.

## 5. Firewall Configuration

### Step 1: Configure Default Policies

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

These policies deny incoming connections by default while allowing outgoing connections.

### Step 2: Allow SSH Traffic

```bash
sudo ufw allow 22/tcp
```

This rule permits incoming SSH connections over TCP port 22.

### Step 3: Enable the Firewall

```bash
sudo ufw enable
```

The firewall was successfully activated.

### Step 4: Verify Configuration

```bash
sudo ufw status verbose
```

The output confirmed:

- Status: Active
- Logging: On (low)
- Default incoming policy: Deny
- Default outgoing policy: Allow
- Default routed policy: Deny
- SSH port 22: Allowed

## 6. Testing Firewall Rules

A temporary Python HTTP server was created to test incoming connections.

### Start the Test Server

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

### Test 1: Local Connectivity

```bash
curl http://127.0.0.1:8080
```

The server returned an HTML directory listing.

### Test 2: Allow Incoming Traffic

```bash
sudo ufw allow 8080/tcp
```

The Windows host accessed the Ubuntu server using:

```text
http://192.168.56.101:8080
```

The directory listing loaded successfully, confirming that the incoming connection was accessible while the allow rule was present.

### Test 3: Block Incoming Traffic

The temporary allow rule was removed:

```bash
sudo ufw delete allow 8080/tcp
```

The Windows host then tested the connection using PowerShell:

```powershell
Test-NetConnection 192.168.56.101 -Port 8080
```

Result:

```text
TcpTestSucceeded : False
```

Firefox also displayed a connection failure when accessing the same address.

This demonstrated that new incoming TCP connections to port 8080 were blocked after removing the allow rule.

## 7. Final Firewall Configuration

The final firewall configuration was verified using:

```bash
sudo ufw status verbose
```

Final configuration:

| Setting | Configuration |
|---|---|
| Firewall status | Active |
| Incoming traffic | Deny |
| Outgoing traffic | Allow |
| Routed traffic | Deny |
| SSH TCP port 22 | Allowed |
| TCP port 8080 | No allow rule |

The temporary Python server was also stopped after testing.

## 8. Screenshots and Evidence

The following screenshots are included:

1. Task2_Firewall_Configuration.png
2. Task2_Allowed_Connection.png
3. Task2_Blocked_Connection.png
4. Task2_Blocked_Browser.png

These screenshots demonstrate the firewall configuration and the successful and blocked connection tests.

## 9. Conclusion

In this task, UFW was successfully configured and enabled on Ubuntu Linux. Default firewall policies were established, SSH access was permitted, and incoming traffic was tested using a temporary Python HTTP server.

The testing demonstrated that port 8080 was accessible when an allow rule was configured and that new incoming connections were blocked after removing the rule.

This task provided practical experience in Linux firewall configuration, network traffic control, and basic firewall testing.

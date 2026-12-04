# Task 2: Basic Firewall Configuration with UFW

## Overview
This project demonstrates the configuration and testing of a Linux firewall using Uncomplicated Firewall (UFW) on Ubuntu.

The firewall was configured to deny incoming traffic by default, allow outgoing traffic, and permit SSH connections.

## Objectives
- Understand basic firewall concepts.
- Configure UFW on Ubuntu.
- Set default incoming and outgoing policies.
- Create firewall allow and deny rules.
- Test network connectivity through firewall rules.

## Environment
- OS: Ubuntu 26.04.1 LTS
- Virtualization: Oracle VirtualBox
- Firewall: UFW 0.36.2
- Test server: Python HTTP Server
- Test port: 8080

## Configuration

Default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Enable firewall:

```bash
sudo ufw enable
```

Verify firewall:

```bash
sudo ufw status verbose
```

## Testing

A temporary Python HTTP server was started on TCP port 8080:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

The port was temporarily allowed:

```bash
sudo ufw allow 8080/tcp
```

The Windows host successfully accessed the Ubuntu VM at:

`http://192.168.56.101:8080`

The allow rule was then removed:

```bash
sudo ufw delete allow 8080/tcp
```

A Windows PowerShell connection test returned:

`TcpTestSucceeded : False`

This demonstrated that new incoming TCP connections to port 8080 were blocked.

## Evidence

Screenshots are available in the `screenshots/` directory:

1. `Task2_Firewall_Configuration.png`
2. `Task2_Allowed_Connection.png`
3. `Task2_Blocked_Connection.png`
4. `Task2_Blocked_Browser.png`

## Results

- UFW was successfully enabled.
- Incoming traffic was denied by default.
- Outgoing traffic was allowed.
- SSH port 22 was permitted.
- Port 8080 was accessible when explicitly allowed.
- New incoming connections to port 8080 were blocked after removing its allow rule.

## Conclusion

This project demonstrates how UFW can be used to manage network traffic and protect an Ubuntu system through firewall rules. Practical testing showed the difference between permitted and blocked incoming connections.

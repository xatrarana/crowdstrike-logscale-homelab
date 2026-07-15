# ð¡ï¸ Home SOC Lab with CrowdStrike LogScale

## Objective

Build a home SOC lab that simulates a small enterprise environment using VMware and centralizes logs into **CrowdStrike LogScale**.

The lab will include:

- Ubuntu Server (LogScale Collector)
- Windows Server
- Windows 10
- Kali Linux (Attack Machine)
- OPNsense Firewall
- VyOS Router
- Security Onion (IDS/NDR)

---

# Current Environment

## Already Installed

- VMware Workstation
- Ubuntu Server (Minimal)
- Windows 10
- Kali Linux

---

# Components to Install

## 1. Ubuntu Server (Already Installed)

**Purpose**

- LogScale Collector
- Linux log collection
- Syslog server

**Install**

- CrowdStrike LogScale Collector
- auditd
- rsyslog
- nginx (optional)
- Docker (optional)

**Collect**

- `/var/log/auth.log`
- `/var/log/syslog`
- `/var/log/audit/audit.log`
- Nginx logs
- Docker logs
- MySQL/PostgreSQL logs

**Receive**

- Syslog from firewall
- Syslog from router

---

## 2. Windows Server 2022 Evaluation

**Purpose**

- Windows Event Logs
- Active Directory (optional)
- Group Policy
- Sysmon
- Windows Event Forwarding (optional)

**Install**

- Sysmon
- PowerShell Logging

**Collect**

- Security
- System
- Application
- PowerShell
- Sysmon

**Generate**

- Login events
- Failed logins
- User creation
- Service creation
- Scheduled tasks
- PowerShell execution

---

## 3. Windows 10 (Already Installed)

**Purpose**

Generate endpoint logs.

**Collect**

- Windows Event Logs
- Defender
- PowerShell
- Sysmon

**Generate**

- Login
- Failed login
- Browser activity
- File creation
- USB insertion
- Process execution

---

## 4. Kali Linux (Already Installed)

**Purpose**

Attack simulation.

**Tools**

- nmap
- hydra
- netcat
- curl
- wget
- tcpdump
- ssh
- scp
- metasploit (optional)

**Practice**

- Port scanning
- SSH brute force
- Reverse shell
- HTTP requests
- DNS requests

---

## 5. OPNsense Firewall

**Purpose**

Enterprise firewall.

**Features**

- Firewall
- NAT
- DHCP
- DNS
- VPN
- IDS/IPS (Suricata)

**Logs**

- Firewall
- DHCP
- DNS
- VPN
- NAT
- IDS alerts

**Forward**

Syslog â Ubuntu LogScale Collector

---

## 6. VyOS Router

**Purpose**

Enterprise router.

**Practice**

- Static routing
- OSPF
- BGP
- VLAN
- NAT
- VPN

**Logs**

- Routing
- Interface status
- Authentication
- VPN

**Forward**

Syslog â Ubuntu LogScale Collector

---

## 7. Security Onion

**Purpose**

Network Detection & Response (NDR)

Includes

- Zeek
- Suricata
- Fleet
- Elastic
- Wazuh

**Logs**

- DNS
- HTTP
- HTTPS
- TLS
- SSH
- SMB
- FTP
- IDS alerts
- Network connections

---

# VMware Network Design

```
                  Internet
                      â
              VMnet0 (Bridged)
                      â
                 OPNsense WAN
                      â
              OPNsense LAN
                      â
                VMnet10 (LAN)
                      â
      âââââââââââââââââ¼âââââââââââââââââ
      â               â                â
 Ubuntu Server   Windows Server   Windows 10
      â                                â
      âââââââââââââââââ¼âââââââââââââââââ
                      â
                 Kali Linux
                      â
                 (Attack Machine)
```

---

# Virtual Networks

## VMnet0

Bridged

Purpose

Internet access.

---

## VMnet10

LAN

Subnet

```
192.168.10.0/24
```

Connected

- Ubuntu Server
- Windows Server
- Windows 10
- Kali Linux
- OPNsense LAN
- VyOS LAN

---

## VMnet20 (Optional)

Used between router/firewall if needed.

---

# Log Flow

```
Linux Logs
        â
        â¼
 Ubuntu LogScale Collector
        â
        â¼
 CrowdStrike LogScale

Windows Logs
        â
        â¼
 Ubuntu Collector
        â
        â¼
 CrowdStrike LogScale

Firewall Logs
        â
        â¼
 Syslog
        â
        â¼
 Ubuntu Collector
        â
        â¼
 CrowdStrike LogScale

Router Logs
        â
        â¼
 Syslog
        â
        â¼
 Ubuntu Collector
        â
        â¼
 CrowdStrike LogScale

Security Onion Alerts
        â
        â¼
 Ubuntu Collector
        â
        â¼
 CrowdStrike LogScale
```

---

# Linux Practice

Generate

- SSH login
- Failed SSH
- sudo
- su
- chmod
- chown
- useradd
- userdel
- systemctl
- curl
- wget
- cron
- auditd events

---

# Windows Practice

Generate

- Event ID 4624 (Successful Login)
- Event ID 4625 (Failed Login)
- User Creation
- Service Creation
- Registry Changes
- PowerShell
- Sysmon Process Creation
- Defender Alerts

---

# Firewall Practice

Generate

- Allow traffic
- Block traffic
- Port scan
- NAT
- DHCP lease
- DNS request
- VPN login
- IDS alerts

---

# Router Practice

Generate

- Interface up/down
- Static route changes
- OSPF neighbor changes
- VLAN configuration
- VPN events

---

# IDS Practice

Generate

- Port scans
- SSH brute force
- HTTP requests
- DNS queries
- SMB traffic
- Reverse shell
- Malware test files (EICAR)

---

# Dashboards to Build in LogScale

## Linux

- SSH logins
- Failed logins
- sudo usage
- auditd events
- File changes

---

## Windows

- Login success/failure
- PowerShell
- Sysmon
- Defender
- User creation

---

## Firewall

- Allowed traffic
- Blocked traffic
- IDS alerts
- VPN
- DHCP
- DNS

---

## Router

- Interface status
- Routing events
- VPN
- Authentication

---

## Network

- DNS
- HTTP
- HTTPS
- SMB
- SSH
- Port scans

---

# Detection Ideas

## Linux

- Multiple failed SSH logins
- New user creation
- sudo execution
- chmod 777
- Cron modification
- curl/wget downloads

## Windows

- Event ID 4625
- PowerShell execution
- New administrator account
- Service installation
- Scheduled task creation

## Firewall

- Port scan detection
- Multiple blocked connections
- VPN login
- IDS alerts

## Router

- Route changes
- Interface failures
- Authentication failures

## IDS

- SSH brute force
- Port scans
- Malware traffic
- Reverse shell
- Suspicious DNS

---

# Learning Roadmap

## Phase 1

- Ubuntu Server
- LogScale Collector
- Linux logs

---

## Phase 2

- Windows Server
- Windows Event Logs
- Sysmon

---

## Phase 3

- OPNsense Firewall
- Syslog forwarding

---

## Phase 4

- VyOS Router
- Routing
- VLAN
- NAT

---

## Phase 5

- Security Onion
- Zeek
- Suricata
- Network detections

---

# Final Goal

Build a complete enterprise-style SOC lab capable of collecting and analyzing logs from:

- Ubuntu Linux
- Windows Server
- Windows 10
- OPNsense Firewall
- VyOS Router
- Security Onion
- Kali Linux attack activity

All logs will be centralized in **CrowdStrike LogScale**, where dashboards, parsers, alerts, and detection rules can be created to simulate real-world SOC monitoring.


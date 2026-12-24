# Practical System Administration and Network Services Implementation

**Course:** System Administration 2  
**Assessment:** Coursework 1 – Technical Report  
**Student:** M V S Fernando  
**Index Number:** COHNDNE252F-001  
**Project Type:** Individual Practical Coursework  
**Date:** November 2026

## 1. Project Overview

This project demonstrates the practical implementation of network security, web traffic management, load balancing, and automated backup services using virtualised Linux-based environments.

The coursework was divided into three main areas:

1. Firewall configuration, network segmentation, proxy services, and bandwidth management.
2. Web server load balancing using HAProxy.
3. Automated file backups using rsync and cron scheduling.

The practical environment was developed using VMware Workstation, with pfSense and Linux virtual machines simulating an enterprise-style network infrastructure.

## 2. Project Objectives

- Configure pfSense as a central firewall and network gateway.
- Implement multiple network segments using VLAN-like isolated network interfaces.
- Configure DHCP and firewall access-control rules.
- Deploy Squid proxy and SquidGuard web filtering.
- Generate web usage reports using LightSquid.
- Configure bandwidth limiters.
- Implement weighted load balancing using HAProxy.
- Automate remote backups using rsync.
- Configure timestamp-based backup rotation and retention.
- Schedule backup operations using cron.
- Verify configurations through practical testing and troubleshooting.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtualisation environment |
| pfSense | Firewall, routing, DHCP and traffic management |
| Squid | Web proxy service |
| SquidGuard | Website filtering |
| LightSquid | Web usage reporting |
| HAProxy | Web server load balancing |
| Linux / CentOS | Server administration |
| rsync | File synchronisation and backups |
| Bash | Backup automation scripting |
| Cron | Scheduled task execution |
| SSH | Secure remote administration |

## 4. Practical Implementation

### 4.1 Firewall, Proxy and Network Security

Implemented a multi-network firewall architecture using pfSense.

Key activities:
- Configured WAN, LAN1, LAN2 and DMZ interfaces.
- Established separate IP address ranges for internal networks.
- Configured DHCP services for client address allocation.
- Created firewall rules to control inter-network communication.
- Configured Squid proxy on port 3128.
- Created proxy access-control lists.
- Configured SquidGuard website filtering.
- Explored LightSquid web usage reports.
- Created download and upload bandwidth limiters.

### 4.2 Web Server Load Balancing

Configured HAProxy to distribute incoming web requests across three backend web servers.

**Weighted distribution:**

| Backend Server | Weight | Intended Traffic Share |
|---|---:|---:|
| Web Server A | 5 | 50% |
| Web Server B | 3 | 30% |
| Web Server C | 2 | 20% |

Key activities:
- Configured three backend web servers.
- Applied weighted server distribution.
- Configured the HAProxy frontend.
- Enabled the HAProxy statistics page.
- Configured firewall access for the monitoring interface.
- Verified backend server availability through HAProxy statistics.

### 4.3 Automated Backup and Deployment

Implemented a Linux-based backup process using rsync and Bash scripting.

Key activities:
- Created a backup shell script.
- Transferred files from a source directory to a remote backup destination.
- Used timestamp-based backup directory rotation.
- Implemented a seven-day backup retention policy.
- Configured cron to schedule automatic backup execution.
- Redirected execution output to a log file.
- Verified backup activity through logs and destination files.

## 5. Network Architecture

The virtualised environment included:

- pfSense firewall as the central gateway.
- WAN connectivity through VMware NAT.
- Separate LAN1 and LAN2 internal networks.
- An isolated DMZ network.
- Client virtual machines for connectivity testing.
- Linux-based servers for load balancing and backup activities.

The architecture demonstrated how network segmentation and firewall policies can control communication between different network zones.

## 6. Testing and Verification

Practical verification included:

- WAN connectivity testing.
- DHCP address allocation checks.
- Firewall rule and network connectivity testing.
- SSH and HTTP connectivity checks.
- Browser proxy configuration and access testing.
- LightSquid usage report inspection.
- SquidGuard filtering configuration checks.
- Download speed testing.
- HAProxy backend availability monitoring.
- Backup execution log inspection.
- Verification of transferred files in the backup destination.

Some configurations were only partially verified during the coursework. The project report documents the observed results, troubleshooting activities, and limitations rather than claiming that every feature was fully validated.

## 7. Key Learning Outcomes

This coursework provided practical experience in:

- Network segmentation and firewall administration.
- Centralised network access control.
- Proxy services and web filtering.
- Bandwidth management.
- Load balancing and backend server monitoring.
- Linux system administration.
- Bash scripting and task automation.
- Remote file synchronisation and backup management.
- Troubleshooting and technical documentation.

## 8. Project Documentation

The accompanying technical report contains:

- Practical configuration procedures.
- Network architecture and addressing information.
- Configuration screenshots and evidence.
- Testing results and observations.
- Troubleshooting activities.
- Technical findings and limitations.

## 9. Disclaimer

This project was completed as individual academic coursework for the System Administration 2 module. All configurations and testing were performed within a virtualised laboratory environment and do not represent a production enterprise deployment.

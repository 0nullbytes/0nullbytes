# 📚 Guides

> ✪ **0nullbytes** ✪ · _"Am always root not unless stated otherwise!"_  
> 📚 For educational use only. 🛡️ Provided as-is, no warranties. 🔥 You are responsible for your actions.

Hands-on notes from my home lab and infrastructure/security work, grouped by topic. Hostnames, IPs and credentials have been replaced with placeholders.

## [CVEs](CVEs/)
Notes on specific CVEs.

- [PHP CVE 2026 109618 and 109619](CVEs/PHP-CVE-2026-109618-and-109619.md)

## [Homelab Proxmox](Homelab-Proxmox/)
Building a Proxmox home lab: router and network layout, Proxmox management, pfSense firewall, Windows VMs, RAID storage.

- [01 Router Configuration](Homelab-Proxmox/01-Network/01-Router-Configuration.md)
- [02 Network Map](Homelab-Proxmox/01-Network/02-Network-Map.md)
- [03 Ubuntu Static Networking Netplan](Homelab-Proxmox/01-Network/03-Ubuntu-Static-Networking-Netplan.md)
- [01 Proxmox Management](Homelab-Proxmox/02-Proxmox/01-Proxmox-Management.md)
- [02 Windows 11 VM on Proxmox](Homelab-Proxmox/02-Proxmox/02-Windows-11-VM-on-Proxmox.md)
- [01 pfSense on Proxmox](Homelab-Proxmox/03-pfSense/01-pfSense-on-Proxmox.md)
- [01 RAID 60 with mdadm and LUKS](Homelab-Proxmox/04-Storage/01-RAID-60-with-mdadm-and-LUKS.md)
- [Lab Roadmap](Homelab-Proxmox/Lab-Roadmap.md)

## [Linux Admin](Linux-Admin/)
Linux admin notes: auditd, iptables, secure disk wipe, desktop over XRDP.

- [01 auditd on Debian](Linux-Admin/01-auditd-on-Debian.md)
- [02 iptables Rules Files](Linux-Admin/02-iptables-Rules-Files.md)
- [03 Secure Disk Wipe with shred](Linux-Admin/03-Secure-Disk-Wipe-with-shred.md)
- [04 XFCE and XRDP on Ubuntu Server](Linux-Admin/04-XFCE-and-XRDP-on-Ubuntu-Server.md)

## [Nagios](Nagios/)
Nagios Core: server build, configuration, NRPE/NSClient++ client monitoring and reporting.

- [01 Nagios Core Server Setup](Nagios/01-Server/01-Nagios-Core-Server-Setup.md)
- [02 Nagios Server Configuration](Nagios/01-Server/02-Nagios-Server-Configuration.md)
- [03 Email Notification Commands](Nagios/01-Server/03-Email-Notification-Commands.md)
- [04 Hosts and Hostgroups](Nagios/01-Server/04-Hosts-and-Hostgroups.md)
- [05 Serve NRPE Guide from Nagios Web](Nagios/01-Server/05-Serve-NRPE-Guide-from-Nagios-Web.md)
- [01 Client Monitoring NRPE and NSClient](Nagios/02-Clients/01-Client-Monitoring-NRPE-and-NSClient.md)
- [02 System Checks Linux and Windows](Nagios/02-Clients/02-System-Checks-Linux-and-Windows.md)
- [03 Windows Logged In Users Check](Nagios/02-Clients/03-Windows-Logged-In-Users-Check.md)
- [01 Nagios Config Parser Report](Nagios/03-Reporting/01-Nagios-Config-Parser-Report.md)
- [References](Nagios/References.md)

## [Suricata](Suricata/)
Suricata IDS: install, rulesets, custom rules, alert testing and shipping logs to Wazuh.

- [01 Suricata IDS Install Configure and Wazuh](Suricata/01-Suricata-IDS-Install-Configure-and-Wazuh.md)

## [Virtualization](Virtualization/)
Virtualization concepts and VMware ESXi patching.

- [01 Virtualization Concepts](Virtualization/01-Virtualization-Concepts.md)
- [02 VMware ESXi Patching](Virtualization/02-VMware-ESXi-Patching.md)

## [Wazuh](Wazuh/)
Wazuh SIEM: server install, agents, file integrity monitoring, YARA integration, detection rules, indexer API.

- [01 Wazuh Server Install and Agents](Wazuh/01-Wazuh-Server-Install-and-Agents.md)
- [02 File Integrity Monitoring](Wazuh/02-File-Integrity-Monitoring.md)
- [03 YARA Integration](Wazuh/03-YARA-Integration.md)
- [04 Attack Simulation and Detection Rules](Wazuh/04-Attack-Simulation-and-Detection-Rules.md)
- [05 Attacker VM Sample Scans](Wazuh/05-Attacker-VM-Sample-Scans.md)
- [06 Indexer Dev Tools API](Wazuh/06-Indexer-Dev-Tools-API.md)


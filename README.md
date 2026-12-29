# Cybersecurity Home Lab

A hands-on virtualized lab environment built to simulate enterprise security operations, Active Directory administration, penetration testing, and incident response — end to end.

---

## Overview

This lab was built entirely on a Windows host using Oracle VirtualBox with no external infrastructure or cloud costs. It covers the full security lifecycle: from standing up an enterprise domain, hardening it, attacking it, detecting the attacks, responding to the incident, and remediating the vulnerabilities found.

---

## Lab Environment

| System | Role | IP Address |
|---|---|---|
| Windows Server 2022 | Domain Controller — AD DS, Splunk SIEM | 192.168.56.10 |
| Windows 11 | Domain Workstation — Splunk Forwarder | 192.168.56.30 |
| Kali Linux | Attacker VM — Nmap, Hydra, Metasploit | 192.168.56.20 |
| Metasploitable 2 | Vulnerable Target | 192.168.56.104 |

All VMs communicate over a VirtualBox host-only network (192.168.56.0/24). See [Evidence and Known Limitations](#evidence-and-known-limitations) for a note on internet isolation.

---

## Network Topology

```mermaid
flowchart TB
    HOST["Physical host<br/>Windows, Oracle VirtualBox"]
    subgraph LAB["Host-only network: 192.168.56.0/24"]
        DC["Windows Server 2022<br/>Domain controller, Splunk<br/>192.168.56.10"]
        WIN["Windows 11<br/>Domain workstation<br/>192.168.56.30"]
        KALI["Kali Linux<br/>Attacker VM<br/>192.168.56.20"]
        MSF["Metasploitable 2<br/>Vulnerable target<br/>192.168.56.104"]
    end
    HOST --- LAB
    WIN -->|"Security logs (Universal Forwarder)"| DC
    KALI -->|"Hydra, SMB 445"| WIN
    KALI -->|"Nmap and Metasploit, FTP 21"| MSF
```

---

## Lab Phases

| Phase | Topic | Key Tools |
|---|---|---|
| [Phase 1](phase-1-environment-setup.md) | Environment Setup and Active Directory Deployment | VirtualBox, Windows Server 2022, AD DS |
| [Phase 2](phase-2-ad-hardening.md) | Active Directory Hardening | GPMC, Audit Policies, Account Lockout |
| [Phase 3](phase-3-network-segmentation.md) | Network Isolation and Firewall Configuration | VirtualBox Host-Only, Windows Firewall |
| [Phase 4](phase-4-attack-simulation.md) | Attack Simulation and Penetration Testing | Nmap, Hydra, Metasploit |
| [Phase 5](phase-5-splunk-deployment.md) | Splunk SIEM Deployment and Monitoring | Splunk Enterprise, Universal Forwarder, SPL |
| [Phase 6](phase-6-incident-response.md) | Incident Response | Splunk, VirtualBox Snapshots, Event Viewer |
| [Phase 7](phase-7-vulnerability-scanning.md) | Vulnerability Scanning and Remediation | Nessus Essentials |

---

## Evidence and Known Limitations

**Status:** This lab has been retired and its virtual machines are no longer available. The write-ups are kept as a record of the project, and items marked "not validated" were not tested before it was retired.

**Screenshots from the lab:** VirtualBox, Active Directory, Group Policy, Windows Firewall, Nmap, Metasploit, and Hydra.

**Illustrative mockups:** The Splunk and Nessus dashboard images in Phases 5, 6, and 7. They show the intended layout, and their figures are not lab results. Each one is labelled.

**Known limitations:**

- The four VMs share one subnet, so the lab demonstrates isolation rather than segmentation between zones.
- The Phase 1 screenshot shows a second (NAT) network adapter on Metasploitable 2, so that VM was not fully isolated when it was captured.
- The captured Hydra run shows one login attempt, which is not enough to test the 5-attempt lockout policy.

**If I rebuilt the lab, I would:**

- Disable every NAT adapter before starting Metasploitable 2
- Capture live Splunk and Nessus results
- Test account lockout with a dedicated test account and monitor Event ID 4740
- Add a second subnet with a firewall between zones

---

## Skills Demonstrated

- Virtualization and lab design
- Windows Server and Active Directory administration
- Group Policy configuration and security hardening
- Network isolation and firewall rule management
- Penetration testing — reconnaissance, exploitation, credential attacks
- SIEM deployment, log forwarding, and SPL querying
- Incident response — detection, containment, remediation, recovery
- Vulnerability assessment and remediation
- Security documentation

---

## Tools and Technologies

Oracle VirtualBox · Windows Server 2022 · Windows 11 · Kali Linux · Active Directory · Group Policy · Splunk Enterprise · Splunk Universal Forwarder · Nmap · Hydra · Metasploit Framework · Nessus Essentials · Windows Event Viewer

---

## Repository Structure

```
cybersecurity-home-lab/
├── README.md
├── phase-1-environment-setup.md
├── phase-2-ad-hardening.md
├── phase-3-network-segmentation.md
├── phase-4-attack-simulation.md
├── phase-5-splunk-deployment.md
├── phase-6-incident-response.md
├── phase-7-vulnerability-scanning.md
└── assets/          # Lab screenshots and labelled mockups
```

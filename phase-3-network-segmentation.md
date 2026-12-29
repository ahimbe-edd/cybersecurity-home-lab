# Phase 3: Network Isolation and Firewall Configuration

**Objective:** Contain lab traffic on a dedicated host-only network while enabling secure communication between virtual machines.

---

## Tools Used

- Oracle VirtualBox
- Windows Firewall
- Host-Only Networking (192.168.56.0/24)

---

## Steps Performed

1. Configured VirtualBox Host-Only networking adapter
2. Placed lab traffic on a dedicated host-only network
3. Added Metasploitable 2 to the internal network
4. Assigned static IP addresses to all virtual machines
5. Verified communication between systems via ping
6. Configured Windows Defender Firewall rules on the Windows Server 2022 VM

---

## IP Address Configuration

| System | Role | IP Address |
|---|---|---|
| Windows Server 2022 | Domain Controller | 192.168.56.10 |
| Kali Linux | Attacker VM | 192.168.56.20 |
| Windows 11 | Domain Workstation | 192.168.56.30 |
| Metasploitable 2 | Vulnerable Target | 192.168.56.104 |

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

## Firewall Traffic Rules

| Direction | Protocol / Port | Action |
|---|---|---|
| Inbound | SMB — 445 | Allow |
| Inbound | LDAP — 389 | Allow |
| Inbound | Kerberos — 88 | Allow |
| Inbound | DNS — 53 | Allow |
| Inbound | Splunk management — 8089 | Allow |
| Inbound | FTP — 21 | Block |
| Inbound | Telnet — 23 | Block |


![Windows Defender Firewall inbound rules](assets/Allow-Block-Ports.png)

*Figure 1. Inbound rules on the Windows Server 2022 domain controller. They protect that server only and do not filter traffic between other VMs.*

**Note:** Port 8089 is Splunk's management port. Universal Forwarders usually send data to a separate receiving port, 9997 by convention, which should be confirmed and documented in the next rebuild.

---

## Security Controls Implemented

- Host-only network for lab traffic
- Windows Firewall rule enforcement
- Static IP addressing on all VMs
- Inbound traffic restrictions on the domain controller

---

## Skills Demonstrated

- Network Isolation
- Virtual Networking
- Firewall Configuration
- IP Address Management
- Secure Lab Design

---

## Lessons Learned

A host-only network reduces exposure to external threats and helps contain intentionally vulnerable systems such as Metasploitable 2.

Isolation depends on every adapter. The Phase 1 screenshot shows a second (NAT) adapter on Metasploitable 2, which can give a VM outbound internet access. It should be disabled before the VM is used again.

All four VMs share one subnet, so this design isolates the lab but does not segment it. A future version will separate the attacker, server, and workstation zones with a firewall.

This phase also demonstrated the importance of isolating penetration testing environments — a standard practice in enterprise security operations.

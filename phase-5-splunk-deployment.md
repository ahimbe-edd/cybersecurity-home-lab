# Phase 5: Splunk SIEM Deployment and Monitoring

**Objective:** Deploy Splunk SIEM for centralized log collection, monitoring, and threat detection across the lab environment.

---

## Tools Used

- Splunk Enterprise (Windows Server 2022)
- Splunk Universal Forwarder (Windows 11)
- Windows Event Viewer
- Kali Linux (log generation)

---

## Steps Performed

1. Installed Splunk Enterprise on Windows Server 2022
2. Installed Splunk Universal Forwarder on Windows 11
3. Configured forwarding of Windows Security logs from workstation to SIEM
4. Configured monitored Event IDs: 4624, 4625, and 4720
5. Generated failed login attempts from Kali Linux to produce log data
6. Queried events in Splunk using SPL
7. Designed security dashboards for visual monitoring

---

## Log Forwarding Architecture

| Component | Host | Role |
|---|---|---|
| Splunk Enterprise | Windows Server 2022 — 192.168.56.10 | Central SIEM, receives and indexes logs |
| Splunk Universal Forwarder | Windows 11 — 192.168.56.30 | Forwards Windows Security logs to SIEM |
| Log source | Kali Linux — 192.168.56.20 | Attack simulation, generates event data |

---

## Event IDs Monitored

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon attempt |
| 4720 | New user account created |

---

## SPL Query Used

```spl
index=main EventCode=4625
```

**Recommended lockout query (not tested in this lab):** Event ID 4740 records account lockouts. For domain accounts it is logged on the domain controller, so that server's Security log must also be collected.

```spl
index=main EventCode=4740
```

---

## Findings

The search above is designed to surface:

- Failed authentication attempts (Event ID 4625)
- The source IP address of the attacking machine
- Patterns and timing that suggest password guessing

Live search results were not captured before the lab was retired, and account lockout detection was not validated.

---

## Dashboard Design

| Dashboard | Purpose |
|---|---|
| Failed Logins by Source IP | Visualizes which IPs are generating authentication failures |
| Account Lockouts Over Time | Tracks lockout frequency and timing patterns |

![Illustrative mockup of a Splunk dashboard](assets/Splunk-Screen.png)

> **Illustrative mockup, not live lab output.** Proposed layout for the failed-login and lockout dashboards. All counts, dates, accounts, and IP addresses are sample data.

---

## Skills Demonstrated

- SIEM Deployment and Configuration
- Log Forwarding and Indexing
- SPL (Search Processing Language)
- Threat Detection
- Security Dashboard Design
- Log Analysis

---

## Lessons Learned

This phase demonstrated the importance of centralized logging and security visibility in enterprise environments.

SIEM platforms significantly improve incident detection and investigation capabilities — an attack like the one in Phase 4 leaves failed-logon events that analysts can search, count, and trace to a source.

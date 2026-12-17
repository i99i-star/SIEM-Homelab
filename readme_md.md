# SIEM Homelab: Attack Detection with Wazuh

> A home lab where I simulate attacks on a Windows 11 machine, detect them with Wazuh, and respond to them.

**Status:** In progress

## Why I built this

I built this lab to document my journey into blue team work and see how SOC analysts investigate and respond to threats in practice. I want to build intuition for using a SIEM naturally, deciphering raw logs to spot attack activity, and moving from detection to actually identifying and stopping an attack.

## Lab architecture

Built in VMware Workstation Pro.

| Machine | Role | OS / version | RAM / CPU |
|---|---|---|---|
| Wazuh server | SIEM | Amazon Linux 2023.12.20260706 (`WAZUH-OVA`) | 4 GB / 2 vCPU |
| Windows 11 Enterprise | Target, runs the Wazuh agent | Windows 11 Enterprise Evaluation (Build 26100) | 4 GB / 2 vCPU |
| Parrot OS Security | Attacker (no agent) | Parrot Security 7.3 (echo) | 3.0 GB / 2 vCPU |

**Network mode:** Mixed — Bridged (Wazuh server) and NAT (Windows 11 and Parrot OS)

```mermaid
flowchart LR
    P[Parrot OS<br/>attacker] -->|simulated attacks| W[Windows 11<br/>target + agent]
    W -->|logs| S[Wazuh server]
```

## Setup

1. **Wazuh server:** Initially attempted a direct installation on Ubuntu before switching to the official Wazuh OVA (`WAZUH-OVA`, running Amazon Linux 2023) deployed in VMware Workstation Pro.
2. **Windows agent enrollment:** Deployed the Wazuh agent on the Windows 11 Enterprise VM using the dashboard deployment command, confirming event forwarding into the Wazuh dashboard.
3. **Extra logging:** Added a configuration entry in `ossec.conf` to forward Windows Defender logs (such as blocked downloads) to the dashboard, though verifying exact log-source attribution is still in progress.

## Objectives

- [x] Build and document the lab
- [ ] Improve visibility with Sysmon and PowerShell logging
- [ ] Simulate 4 attacks
- [ ] Detect them and map each to MITRE ATT&CK
- [ ] Write at least 2 custom detection rules
- [ ] Respond to each attack and automate one response

## Results

| Attack | MITRE ID | Detected by default? | Custom rule? | Report |
|---|---|---|---|---|
| Network scan | T1046 | TBC | TBC | Coming soon |
| RDP brute force | T1110 | TBC | TBC | Coming soon |
| Suspicious PowerShell | T1059.001 | TBC | TBC | Coming soon |
| Scheduled task persistence | T1053.005 | TBC | TBC | Coming soon |

## Screenshots

<!-- e.g. ![Wazuh dashboard showing the Windows agent](images/dashboard.png) -->

## Challenges and fixes

- **Direct Wazuh installation on Ubuntu failed:** Pivoted to deploying the official Wazuh OVA (`WAZUH-OVA`, running Amazon Linux 2023) in VMware Workstation Pro to get a stable baseline running quickly.
- **Missing Windows Defender events in the dashboard:** Added a custom `<localfile>` configuration entry in `ossec.conf` to forward Windows Defender logs (such as blocked downloads). Still verifying whether incoming events originate from that rule or built-in Windows/Wazuh coverage.

## What I learned

- **Hardening Windows with Group Policy:** Using the guidance in the Wazuh dashboard, I learned how to harden Windows systems by adjusting specific Group Policy settings that aren't locked down by default out of the box.

## Disclaimer

All attacks were run against virtual machines I own, in an isolated lab, for learning purposes.
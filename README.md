# Home SOC Lab

A home security operations lab where I practise the daily work of a Junior SOC analyst: collecting logs, monitoring endpoints, detecting attacks and investigating alerts. I'm building it step by step and documenting each exercise as I finish it.

**Goal:** build practical blue-team skills in SIEM, endpoint monitoring, network security and incident investigation.

## Architecture

```
Windows laptop (host)
 ├─ Wazuh agent ── logs and events ──► Wazuh server + dashboard
 │                                     (Ubuntu VM in VirtualBox)
 ├─ Wireshark (network traffic capture)
 └─ [In progress] pfSense firewall VM
```

## Components and status

| Component | Purpose | Status |
|---|---|---|
| Wazuh server and dashboard (Ubuntu VM, VirtualBox) | SIEM: log collection, alerting, dashboards | Built |
| Wazuh agent on Windows endpoint | Sends endpoint logs and events to the SIEM | Built |
| Wireshark | Network traffic capture and analysis | Installed |
| pfSense | Lab firewall, with its logs reviewed in Wazuh | In progress |
| Windows Defender and Wazuh active response | Endpoint protection testing | In progress |
| Attack simulation and custom detection rule | Practise detection and investigation | Planned |

## Exercises

Each exercise is a short write-up of what I ran, what the alerts looked like, how I investigated and what I learned.


- [x] Exercise 01: Brute-force logins against the Windows endpoint, with alert investigation
  - Hydra/xfreerdp RDP brute-force from Kali against `labtarget` account on Windows
  - Detected in Wazuh: repeated failed logons (rule 60122, Event ID 4625), multiple attack-spike bursts (up to 6,144 failures in one run)
  - Bonus finding: Windows account lockout policy triggered as a real defensive control
  - Verified real credentials manually via xfreerdp; disabled lockout threshold (`net accounts /lockoutthreshold:0`) for repeatable testing
  - Wireshark analysis: observed full TCP/TLS handshakes per attempt, RDP cookie leaking username (`mstshash=labtarget`) pre-encryption, retransmissions under load, confirming network-level traffic alone can't distinguish failed vs. successful logins (host-based detection required)

- [x] Exercise 02: Sysmon for enhanced endpoint visibility
  - Installed Sysmon with SwiftOnSecurity's community config on the Windows VM
  - Configured Wazuh agent (`ossec.conf`) to ingest the `Microsoft-Windows-Sysmon/Operational` log channel
  - Confirmed rich process-level detail (full command lines, parent processes, file hashes) vs. plain Windows Security log
  - Investigated real MITRE ATT&CK-mapped alerts: "Application Shimming" (T1546.011) and "Ingress Tool Transfer" (T1105, DLL dropped via Edge), both verified as false positives through process/parent-path analysis
  - Correctly detected manual recon commands (`whoami`, `ipconfig`) as "Discovery activity executed"
  - Dashboard confirmed multiple distinct MITRE techniques captured: Brute Force, Account Access Removal, Ingress Tool Transfer, Discovery

- [ ] Exercise 03: pfSense network-layer firewall (in progress)
  - pfSense 2.9.2 installed in VirtualBox; WAN interface configured (Bridged)
  - Next: add LAN interface (Host-only), isolate Kali onto a separate network segment so pfSense genuinely sits between Kali and the Windows target, then test blocking Kali's IP and compare pfSense firewall logs against Wazuh host-side detection

- [ ] Exercise 04: Second attack type for variety (nmap scan detection, or an initial Atomic Red Team test)

- [ ] Exercise 05: Suricata network intrusion detection, layered with pfSense

- [ ] Exercise 06: Atomic Red Team mapped to MITRE ATT&CK

- [ ] Exercise 07: "Noisy day" exercise — mixing normal activity with a hidden attack

- [ ] Capstone: Formal incident report tying one or more exercises together (summary, timeline, IOCs, impact, remediation, lessons learned)

## Setup guides

- `docs/setup-wazuh.md`: installing the Wazuh server on Ubuntu
- `docs/setup-agent.md`: enrolling the Windows endpoint
- `docs/setup-pfsense.md`: adding the firewall (coming soon)

## Skills practised

SIEM monitoring (Wazuh) · log analysis · endpoint monitoring · network traffic analysis · firewall basics · detection rule writing · incident investigation

## Environment

- Host: Windows laptop, VirtualBox
- Wazuh version: [4.14.10]
- Ubuntu version: [26.04]

## Security notes

This repo contains documentation, configuration snippets and screenshots only. No VM images, agent keys, credentials or personal details are committed.

## About

Built by Alan Roni Mathew. CompTIA Security+ certified, Dubai, UAE. https://www.linkedin.com/in/alanroni/

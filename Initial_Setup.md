
# Initial Lab Setup

## Original Plan

Initially, I planned to run three virtual machines on a single laptop using Oracle VirtualBox:

- Kali Linux – Attack machine
- Windows – Victim endpoint
- Ubuntu – Wazuh SIEM server

The network configuration was planned around:
- Adapter 1: Bridged networking
- Adapter 2: Host-only networking

## Hardware Limitations

During setup, I discovered that my primary laptop had only 8 GB of RAM, rather than the 16 GB I initially expected.

Running three virtual machines simultaneously caused severe performance issues. After approximately 10–15 minutes, the VMs became unresponsive and required a hard reset.

## Revised Architecture

To overcome this limitation, I distributed the lab across two physical laptops.

| Machine | Hardware | Assigned workloads |
|---|---|---|
| Primary laptop | 8 GB RAM | Kali Linux |
| Secondary laptop | 16 GB RAM | Windows Victim VM, Ubuntu Wazuh Server |

The secondary laptop is an older work machine with limited video memory. Since the lab workloads are primarily virtualised server and security applications, it is suitable for running background VMs.

As the lab expands, additional endpoints and security tools will be distributed between the two machines based on available resources and their intended use.

## Exercise 01 Environment

| Machine | Role |
|---|---|
| Primary laptop – Kali Linux | Attacker |
| Secondary laptop – Windows VM | Victim |
| Secondary laptop – Ubuntu VM | SIEM / Wazuh server |


# Home SOC Lab

A hands-on cybersecurity lab for practicing system administration, network security, defensive security operations, and offensive security techniques in controlled virtual environments.

## Progress

| Part | Topic | Status |
|---|---|---|
| 1 | Lab Foundation: VMware, Active Directory, Windows Server and Windows 10 Client | ✅ Completed [read the report](Part-1-Lab-Foundation/SOC_Home_Lab_Part1_Lab_Foundation.pdf) |
| 2 | Group Policy, Auditing and Monitoring | ⏳ Next |
| 3 | Vulnerability Assessment and Security Tools | 🗓️ Planned |
| 4 | SOC Operations and Blue Team Practices | 🗓️ Planned |
| 5 | Ethical Hacking and Penetration Testing | 🗓️ Planned |
| 6 | Web Application Security and Web Hacking | 🗓️ Planned |
| 7 | Network Security and Traffic Analysis | 🗓️ Planned |

## Lab Architecture

- **Hypervisor:** VMware Workstation Pro
- **Network:** Isolated VMware LAN Segment – AD Lab
- **Domain:** `corp.example.com`
- **Domain Controller:** Windows Server 2019 with DNS – `192.168.10.10`
- **Client:** Windows 10 22H2 domain-joined machine

| Virtual Machine | vCPU | RAM | Disk |
|---|---:|---:|---:|
| Windows Server 2019 Standard Evaluation | 2 | 2 GB | 60 GB |
| Windows 10 22H2 (64-bit) | 2 | 2 GB | 60 GB |

## What Part 1 Covers

- Configured the virtual lab infrastructure using VMware Workstation Pro.
- Configured a static IP address for the Windows Server.
- Installed and configured Active Directory Domain Services.
- Promoted the server to a Domain Controller for `corp.example.com`.
- Created IT, HR, and Finance Organizational Units.
- Created user accounts within the Organizational Units.
- Configured and joined a Windows 10 client to the domain.
- Completed the first domain user sign-in.

## Future Learning Areas

- **SOC & Blue Team:** SIEM, log analysis, security monitoring, threat detection, and incident response.
- **Vulnerability Assessment:** OpenVAS / Greenbone and vulnerability management.
- **Ethical Hacking & Red Team:** Kali Linux, Metasploit Framework, reconnaissance, and penetration testing.
- **Web Application Security:** Burp Suite, OWASP Top 10, and web vulnerability testing.
- **Network Security:** Wireshark, network traffic analysis, and network security concepts.

## Documentation

Each module will include practical configurations, step-by-step procedures, screenshots, technical explanations, and findings.

## Disclaimer

All security testing and exploitation activities are performed only in authorized, controlled lab environments for educational purposes.

## Author

Aya Abdsattar Al-Rabayah

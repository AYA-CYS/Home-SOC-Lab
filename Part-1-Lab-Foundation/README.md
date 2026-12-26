# Part 1 – Lab Foundation

## Overview

This part establishes the foundation of the Home SOC Lab by building an isolated virtual environment using VMware Workstation Pro.

It covers the installation and configuration of Windows Server 2019, deployment of Active Directory Domain Services (AD DS), creation of the initial domain structure, and integration of a Windows 10 client into the domain.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Server OS | Windows Server 2019 Standard Evaluation |
| Client OS | Windows 10 22H2 (64-bit) |
| Domain | `corp.example.com` |
| Domain Controller IP | `192.168.10.10` |
| Client IP | `192.168.10.20` |
| Network | Isolated VMware LAN Segment – AD Lab |

## What Was Implemented

- Created and configured the virtual machines.
- Installed Windows Server 2019.
- Configured the server with a static IPv4 address.
- Installed Active Directory Domain Services.
- Promoted the server to a Domain Controller.
- Created the `corp.example.com` domain.
- Created IT, HR, and Finance Organizational Units.
- Created initial domain user accounts.
- Prepared and joined a Windows 10 client to the domain.
- Verified domain authentication, client connectivity, and Active Directory computer objects.

## Verification Note

The domain name resolved to the Domain Controller IP. However, `nslookup` displayed an initial DNS timeout and an unknown default server. Further DNS verification is documented in the report.

## Documentation

The complete practical documentation is available in the PDF report:

**SOC Home Lab – Part 1: Lab Foundation**

The report includes step-by-step procedures, screenshots, configuration details, verification results, and technical explanations.

## Next Part

**Part 2 – Group Policy, Auditing and Monitoring**

## Author

Aya Abdsattar Al-Rabayah

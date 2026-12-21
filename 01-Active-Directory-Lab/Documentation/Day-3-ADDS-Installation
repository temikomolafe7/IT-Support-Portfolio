# Day 3 – Active Directory Domain Services Installation

## Project Overview
On Day 3, I configured Windows Server 2025 (`DC01`) as the first Domain Controller in a new Active Directory forest. I installed Active Directory Domain Services (AD DS), configured DNS, and verified the domain controller's functionality.

## Objectives
- Install the Active Directory Domain Services role.
- Create a new Active Directory forest and domain.
- Promote DC01 to a Domain Controller.
- Configure DNS for internal domain name resolution.
- Verify Active Directory and DNS functionality.

## Tools & Technologies
- Windows Server 2025 Standard Evaluation
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Windows PowerShell
- Active Directory Users and Computers
- DNS Manager

## Domain Configuration

| Setting | Configuration |
|---|---|
| Server hostname | DC01 |
| Domain name | company.local |
| NetBIOS name | COMPANY |
| Domain Controller IP | 192.168.10.10 |
| Default gateway | 192.168.10.1 |
| Preferred DNS | 192.168.10.10 |
| Domain Controller role | Global Catalog |

## Implementation
1. Verified the server's static IP configuration and network connectivity.
2. Created a VirtualBox snapshot before installation.
3. Installed the Active Directory Domain Services role through Server Manager.
4. Selected the option to create a new forest using `company.local`.
5. Configured DC01 as a DNS server and Global Catalog.
6. Completed the domain controller promotion and restarted the server.
7. Signed in using the domain Administrator account.
8. Configured the server to use its internal DNS service.
9. Inspected Active Directory Users and Computers and DNS Manager.

## Verification & Testing
The following commands were used to verify the configuration:

- `hostname` – Confirmed the server hostname.
- `Get-ADDomain` – Verified the Active Directory domain.
- `Get-ADForest` – Verified the forest configuration.
- `Get-DnsServerZone` – Inspected DNS zones.
- `nslookup DC01.company.local` – Tested internal DNS resolution.
- `dcdiag` – Performed domain controller diagnostics.
- `Get-Service NTDS, DNS` – Checked Active Directory and DNS service status.

**Results:** [Document which tests passed, failed, or required troubleshooting.]

## Skills Demonstrated
- Windows Server administration
- Active Directory deployment
- Domain controller configuration
- DNS configuration and troubleshooting
- PowerShell administration
- Network configuration and verification
- Virtual machine snapshot management

## Evidence
Screenshots are stored in `Screenshots/Day-3/`.

- Initial network configuration
- Pre-installation snapshot
- AD DS role installation
- New forest configuration
- Prerequisite validation
- Domain Administrator sign-in
- Active Directory and DNS verification
- Domain controller health checks
- Active Directory Users and Computers
- DNS Manager
- Completed VirtualBox snapshot

## Next Steps
- Create organizational units (OUs).
- Create test domain user accounts and security groups.
- Configure user permissions.
- Deploy a Windows 11 Pro workstation VM.
- Join the workstation to `company.local` and test domain authentication.

# Active Directory & Hyper-V Lab (`lab.local`)

Virtualized Windows Server and Windows client lab built in **Hyper-V** to practice identity management, domain join workflows, Group Policy, and core directory troubleshooting.

---

## Lab Architecture & Environment

* **Hypervisor:** Microsoft Hyper-V (local virtualization host)
* **Domain Controller:** Windows Server 2025 configured as the Active Directory Domain Services (AD DS) domain controller for `lab.local`
* **Client Workstation:** Windows 11 Enterprise virtual machine joined to the `lab.local` domain
* **Core Services:** Active Directory Domain Services (AD DS), DNS (integrated with Active Directory), and organizational unit (OU) / user / group administration

---

## What Was Built & Tested

* **Forest / Domain Deployment:** Provisioned the `lab.local` Active Directory domain on Windows Server 2025 and verified core domain controller services and name resolution.
* **Directory Structure & Identity:** Created structured Organizational Units (OUs), test user accounts, security groups, and standard administrative/endpoint naming conventions.
* **Domain Join & Client Integration:** Joined the Windows 11 Enterprise VM to `lab.local`, verified domain authentication, and validated sign-in and policy application from the client side.
* **Policy & Administration:** Tested baseline Group Policy Objects (GPOs) and administrative delegation/management workflows between the server and client VM.

---

## Troubleshooting & Operational Notes

* **DNS & Name Resolution:** Confirmed the Windows 11 Enterprise client points to the `lab.local` DNS resolver so domain join, Kerberos/LDAP lookups, and replication/service discovery work reliably.
* **Snapshot & Checkpoint Discipline:** Used Hyper-V checkpoints before major configuration or policy changes so test states can be rolled back cleanly without rebuilding from scratch.
* **Lab Isolation:** Kept test accounts, domain naming (`lab.local`), and lab VMs cleanly separated from production/home-network credentials and sensitive identifiers.

---

## Planned Next Steps

* Expand Group Policy testing (security baselines, drive/folder policies, or administrative controls) and document specific policy outcomes.
* Add repeatable PowerShell scripts for common AD tasks (bulk user/OU provisioning, group membership checks, and health verification).
* Integrate event log / troubleshooting notes for common domain-join, DNS, and authentication issues.

# Homelab & Infrastructure Portfolio

Documentation, architecture notes, and sanitized configuration guides from building and maintaining a segmented home and studio network, VoIP telephony system, structured cabling rack, and upgraded workstation.

## Projects Included

- **[UniFi Network Security & Optimization](./unifi-network/)**: VLAN segmentation, firewall and DNS/content-filter hardening, Teleport VPN, and planned XGSPON SFP+ gateway bypass on a UniFi Dream Machine SE (`UDM-SE`).
- **[VoIP Telephony (Cisco CP-7841-3PCC + VoIP.ms)](./voip-telephony/)**: SIP sub-account provisioning, audio codec tuning, E911 validation, and studio hybrid integration.
- **[Structured Cabling & Rack Layout](./rack-and-cabling/)**: Rack elevation planning, 24-port Cat6a keystone patch panel termination, and structured cabling standards.
- **[Workstation Hardware Upgrade (HP Pavilion 590-p0066)](./workstation-upgrades/)**: Intel Core i7-9700 CPU swap, 24 GB DDR4 memory configuration, NVIDIA Quadro P400 installation, and 500 GB Seagate IronWolf NVMe SSD + 1 TB HDD storage setup on Windows 11 Pro.
* **[Active Directory and Windows Virtualization Lab](./lab.local/active-directory/README.md)** — Hyper-V virtualization lab featuring a Windows Server 2025 Active Directory domain controller (`lab.local`), integrated DNS, Organizational Units, Group Policy testing, and a domain-joined Windows 11 Enterprise client.

## Technical Skills Demonstrated

- **Network Architecture & Security:** Multi-VLAN design, inter-VLAN isolation, firewall rule auditing, DNS/Private Relay bypass prevention, and remote access via UniFi Teleport.
- **Voice & Telephony:** SIP registration and NAT traversal on VoIP.ms, Cisco 3PCC endpoint provisioning, codec selection, and broadcast hybrid audio routing.
- **Structured Cabling & Rack Integration:** Patch panel port organization, Cat6a termination/patch layout, and thermal/airflow spacing in an equipment rack.
- **Workstation Hardware & OS Deployment:** Desktop CPU, RAM, NVMe/HDD storage, and low-profile GPU upgrades with thermal verification and clean Windows 11 Pro setup.
* **Active Directory & Windows Virtualization:** Deployed a Windows Server 2025 Active Directory Domain Services (AD DS) domain controller (`lab.local`) and domain-joined Windows 11 Enterprise client in Hyper-V, configuring integrated DNS, Organizational Units (OUs), user/group administration, and baseline Group Policy Objects (GPOs).

## Sanitization Note

All configuration examples and diagrams in this repository use placeholder values. Private IPs, public IPs, SIP credentials, phone numbers, DIDs, MAC addresses, and account identifiers are omitted.

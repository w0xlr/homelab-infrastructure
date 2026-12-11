# Structured Cabling & Rack Layout

Physical rack elevation, keystone patch panel termination, PoE/PoE+ power allocation, and Cat6a patch cabling standards for a compact studio and network rack.

---

## Rack Elevation (Top to Bottom)

Installed inside a **Studio Trends STLD46** dual 4U rack desk (right bay):

| Rack Unit | Component | Role / Notes |
| :--- | :--- | :--- |
| **1U (Top)** | **JK Audio Innkeeper PBXport** | Digital telephone hybrid interfacing the Cisco IP phone with the studio mixer |
| **2U** | **24-Port Cat6a Keystone Patch Panel** | Central termination point for workstation, access point, VoIP, and studio runs |
| **3U** | **UniFi Dream Machine SE (`UDM-SE`)** | Core router, firewall, PoE switch, and UniFi Network controller |
| **4U (Bottom)** | *Open 1U Ventilation Space* | Dedicated airflow clearance beneath the `UDM-SE` chassis |

---

## Cabling & Termination Standards

* **Patch Panel:** Modular 24-port keystone patch panel populated with Cat6a keystones for easy port reassignment and maintenance.
* **Patch Cables:** Short-run **Cat6a** patch cables linking active keystone ports cleanly into the `UDM-SE` front switch and PoE ports.
* **Wiring Standard:** Terminated consistently to **TIA/EIA-568B** across all drops and verified for continuity, pair mapping, and link negotiation (`1 Gbps` / `2.5 Gbps` / `PoE`).
* **Serviceability:** Labeled front patch panel ports by room/endpoint role and maintained a 1U thermal gap below the gateway to prevent heat buildup.

---

## Power over Ethernet (PoE / PoE+) Port Allocation

Structured patch panel runs terminate into the `UDM-SE` switch ports, with PoE/PoE+ power delivery mapped by endpoint requirement:

| Port Name | Endpoint / Role | PoE Standard | Switch Port (Current / Planned) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Studio Phone** | Cisco CP-7841-3PCC (VoIP desk phone / studio telephony) | **PoE+** (802.3at) | Port 2 (active) | Powered directly over Ethernet; keep on isolated Voice/Telephony VLAN |
| **Bedroom nano-HD** | UAP-nanoHD (Bedroom ceiling access point) | **PoE** (802.3af) | Port 7 (active) | Fed via patch panel run to bedroom ceiling AP |
| *(Not on switch port)* | UAP-AC-HD (Living area wall-mounted access point) | **PoE+** (802.3at) | *Wireless Mesh (Local PoE Injector)* | Powered locally via PoE injector at the far end of the house; meshed wirelessly rather than hardwired to the rack |
| **Studio Workstation** | Desktop workstation (Management / Trusted LAN) | **None** (Data only) | Port 4 (active) | Standard `1GbE` data link (`PoE` off) |
| **AT&T Fiber** | ISP gateway / planned XGSPON SFP+ WAN link | **None** (Data only) | Port 9 (current) / SFP+ WAN (planned) | Current `1GbE` WAN handoff prior to direct SFP+ bypass |

### Cabling & Power Notes
* **Patch Panel Pass-Through:** Wall and ceiling drops land on the 24-port Cat6a T568B keystone patch panel and jumper to the `UDM-SE`—PoE/PoE+ power travels straight through standard Cat6a patch leads to hardwired powered devices.
* **Local Injector vs. Rack PoE Budget:** Because the `UAP-AC-HD` operates in wireless mesh mode and takes power from its own local PoE injector, it does not consume `UDM-SE` switch port capacity or rack PoE power budget.
* **Thermal & Expansion Spacing:** Keep `1U` of open airflow space below the `UDM-SE` in the rack and verify PoE wattage draw whenever adding new wired powered devices.

---

## Sanitization Notice

All IP subnets, port mappings, and hardware identifiers in this document are sanitized or representative references. Public IP addresses, MAC addresses, serial numbers, and credentials are excluded.

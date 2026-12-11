# Structured Cabling & Rack Layout

Physical rack elevation, keystone patch panel termination, and Cat6a patch cabling standards for a compact studio and network rack.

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

* **Patch Panel:** Modular 24-port keystone patch panel populated with shielded/unshielded Cat6a keystones for easy port reassignment and maintenance.
* **Patch Cables:** Short-run **Cat6a** patch cables linking active keystone ports cleanly into the `UDM-SE` front switch and PoE ports.
* **Wiring Standard:** Terminated consistently to **TIA/EIA-568B** across all drops and verified for continuity, pair mapping, and link negotiation (`1 Gbps` / `2.5 Gbps` / `PoE`).
* **Serviceability:** Labeled front patch panel ports by room/endpoint role and maintained a 1U thermal gap below the gateway to prevent heat buildup.

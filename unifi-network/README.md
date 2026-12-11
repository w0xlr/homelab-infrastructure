# UniFi Network Architecture, Security Hardening & Optimization

Design documentation, VLAN segmentation strategy, firewall/content-filter troubleshooting, and WAN upgrade notes for a home and studio network built around the **UniFi Dream Machine Special Edition (UDM-SE)**.

---

## Core Hardware & Topology

* **Gateway & Controller:** Ubiquiti UniFi Dream Machine Special Edition (`UDM-SE`)
* **Access Points:**
  * `UAP-nanoHD` (ceiling-mounted in bedroom, wired PoE)
  * `UAP-AC-HD` (vertically wall-mounted in main living area, local PoE injector with wireless mesh uplink)
* **WAN Delivery (Current):** AT&T Fiber gateway with onboard Wi-Fi radios disabled, feeding the `UDM-SE` WAN interface
* **WAN Delivery (Planned):** Direct fiber termination into the `UDM-SE` SFP+ WAN port via an **XGSPON SFP+ transceiver** programmed with gateway authentication parameters, eliminating the ISP residential gateway

---

## Network Topology Overview

```mermaid
flowchart LR
    subgraph WAN["WAN / Fiber Edge"]
        ISP["Fiber Drop / ISP"]
        XGSPON["XGSPON SFP+ Transceiver<br/>(Planned Direct WAN Bypass)"]
        VOIPMS["VoIP.ms SIP Trunk<br/>(Cloud POP)"]
    end

    subgraph CORE["Core Gateway & Cabling"]
        PP["24-Port Cat6a<br/>Keystone Patch Panel"]
        UDM["UniFi Dream Machine SE<br/>(UDM-SE Gateway & Switch)"]
    end

    subgraph VLANS["Segmented VLANs"]
        V_MGMT["Management / Trusted<br/>(Workstation, Studio, Remote Access)"]
        V_VOIP["VoIP / Telephony<br/>(Isolated Voice VLAN)"]
        V_IOT["IoT<br/>(Smart Home / Alexa)"]
        V_TV["TV-Net<br/>(Streaming / Media)"]
        V_GUEST["Guest<br/>(Client Isolation)"]
    end

    subgraph WIRELESS["Wireless Access Points & Power"]
        AP_NANO["UAP-nanoHD<br/>(Bedroom, Ceiling-Mounted, Wired PoE)"]
        INJ_HD["Local PoE Injector<br/>(Living Area / Remote End)"]
        AP_HD["UAP-AC-HD<br/>(Living Area, Wall-Mounted, Meshed)"]
    end

    subgraph TELEPHONY["VoIP & Hybrid Audio"]
        PHONE["Cisco CP-7841-3PCC<br/>(PoE Desk Phone)"]
        PBX["JK Audio Innkeeper PBXport<br/>(Telephone Hybrid)"]
        MIXER["Studio Mixer / Broadcast Chain"]
    end

    ISP --> XGSPON
    XGSPON -->|"SFP+ WAN"| UDM
    UDM <-->|"SIP / RTP over WAN"| VOIPMS

    PP <-->|"Cat6a Patch / PoE"| UDM
    UDM --> V_MGMT
    UDM --> V_VOIP
    UDM --> V_IOT
    UDM --> V_TV
    UDM --> V_GUEST

    PP -->|"Wired PoE"| AP_NANO
    INJ_HD -->|"Local PoE Power"| AP_HD
    AP_NANO <-.->|"Wireless Mesh Uplink"| AP_HD

    AP_HD -.->|"SSIDs mapped to VLANs"| V_MGMT
    AP_HD -.-> V_IOT
    AP_HD -.-> V_TV
    AP_HD -.-> V_GUEST
    AP_NANO -.-> V_MGMT
    AP_NANO -.-> V_IOT

    V_VOIP -->|"PoE + Voice VLAN"| PHONE
    PHONE <-->|"Audio Interface"| PBX
    PBX <-->|"Send / Receive Audio"| MIXER
```

---

## VLAN Segmentation Strategy

Traffic is segmented into five isolated virtual networks using RFC 5737 documentation subnets as placeholders:

| VLAN Name | Purpose | Example Subnet | Isolation & Policy Notes |
| :--- | :--- | :--- | :--- |
| **Management / Trusted** | Network infrastructure, workstations, studio gear | `192.0.2.0/24` | Full inter-VLAN management access; restricted from untrusted ingress |
| **VoIP / Telephony** | Cisco CP-7841-3PCC desk phone & VoIP.ms SIP trunk | `198.51.100.0/24` | Isolated from general LAN/IoT; prioritized for low-jitter SIP/RTP traffic |
| **IoT** | Smart home devices, Amazon Echo / Alexa hardware | `203.0.113.0/24` | Blocked from initiating sessions to Trusted/Management; scoped internet access |
| **TV-Net** | Streaming sticks, smart TVs, media players | `192.0.2.128/25` | Isolated from Trusted LAN; excluded from strict content filtering to prevent DRM/CDN breakage |
| **Guest / Untrusted** | Visitor devices and mobile endpoints | `198.51.100.128/25` | Client isolation enabled; internet-only access |

---

## Security Hardening & Troubleshooting Fixes

Iterative firewall and policy audits resolved several real-world conflicts between strict security rules and everyday device functionality:

### 1. Amazon Alexa / Echo Connectivity Fix
* **Symptom:** Broad outbound/inter-VLAN restrictions and overly aggressive DNS/content filtering disrupted Amazon Echo voice processing and cloud control.
* **Resolution:** Audited active firewall drop logs to isolate the exact rule blocking required AWS/Alexa endpoints, narrowed the rule scope so IoT devices remain isolated from internal VLANs without breaking required cloud API traffic, and verified consistent voice response.

### 2. Streaming Media Compatibility (`TV-Net`)
* **Symptom:** Enabling network-wide content filtering broke authentication and video playback across multiple streaming services.
* **Resolution:** Removed the `TV-Net` VLAN from the strict content-filter profile while maintaining full Layer 2/Layer 3 isolation between `TV-Net` and internal management/workstation networks.

### 3. Preventing Mobile Content-Filter & DNS Bypasses (iOS)
* **Symptom:** iPhones could bypass local DNS enforcement and content filtering using iCloud Private Relay, encrypted DNS (DoH/DoT), or alternate DNS resolvers.
* **Resolution:**
  * Blocked outbound DNS (`TCP/UDP 53`) and DNS-over-TLS (`TCP 853`) to external resolvers, redirecting or forcing queries through the `UDM-SE` gateway.
  * Blocked Apple iCloud Private Relay canary domains (`mask.icloud.com`, `mask-h2.icloud.com`) via DNS/content policy so iOS devices fall back to standard local DNS resolution.
  * Enabled **MAC Address Randomization / Private Wi-Fi Address** tracking awareness and enforced consistent VLAN assignment per SSID.

### 4. Remote Access & Inbound Attack Surface Reduction
* **Teleport VPN:** Kept UniFi **Teleport** active for zero-config, encrypted remote access into the home network without exposing static management ports.
* **Inbound Port `443` Audit:** Audited external port exposure and confirmed the UniFi iOS mobile app manages the `UDM-SE` via UniFi cloud/relay authentication rather than requiring open inbound `TCP 443` on the WAN interface, allowing unnecessary inbound `443` rules to be closed.

---

## Planned Upgrade: AT&T Gateway Bypass (XGSPON SFP+)

To eliminate double-NAT, remove an unnecessary hardware hop, and reduce rack heat/power draw, the ISP residential gateway is scheduled for full removal:

1. **Transceiver Prep:** Program an **XGSPON SFP+ ONT transceiver** with the required serial number, SLID/PLOAM, and 802.1X/EAP authentication parameters extracted from the ISP gateway (stored offline; omitted from this repository).
2. **Physical Cutover:** Move the incoming fiber drop directly into the XGSPON SFP+ module seated in the `UDM-SE` WAN SFP+ port (`Port 10`).
3. **Verification:** Confirm PON link state (`O5` operational status), verify public WAN IP assignment directly on the `UDM-SE`, test Teleport VPN reconnection, and validate outbound VoIP registration with VoIP.ms.

---

## Sanitization Notice

All IP subnets, port mappings, and hardware identifiers in this document are sanitized placeholders. Public IP addresses, MAC addresses, serial numbers, 802.1X certificates, and VPN keys are excluded.

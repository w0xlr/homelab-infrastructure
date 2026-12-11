# VoIP Telephony Deployment (Cisco CP-7841-3PCC + VoIP.ms)

Provisioning, SIP registration, codec optimization, and E911 validation notes for deploying an enterprise IP desk phone on a cloud SIP trunk.

---

## Hardware & Service Overview

* **Endpoint:** Cisco IP Phone `CP-7841-3PCC-K9` (Multiplatform / 3PCC firmware)
* **Power & Connectivity:** Power over Ethernet (`PoE` 802.3af) via `UDM-SE` PoE switch port, assigned to the isolated VoIP VLAN (`198.51.100.0/24`)
* **SIP Provider:** VoIP.ms (dedicated SIP sub-account)
* **Studio / Broadcast Integration:** Bridged to a **JK Audio Innkeeper PBXport** digital hybrid via handset/headset interface for broadcast call-in capability

---

## Configuration & Provisioning Steps

1. **VoIP.ms Sub-Account & Trunk Setup:**
   * Created a dedicated SIP sub-account isolated from the primary account login.
   * Selected a geographically close Point of Presence (`POP`) server to minimize round-trip latency and jitter.
   * Enabled **NAT Keep-Alive** and configured standard SIP UDP registration (`Port 5060`).
2. **Cisco 3PCC Web UI Configuration (`Ext 1`):**
   * Accessed the phone's local web interface (`Admin Login` > `Advanced`).
   * Configured **Proxy** (`<region>.voip.ms`), **User ID** (`<subaccount_id>`), and **Password** (`<redacted>`).
   * Enabled **NAT Mapping Enable** and **NAT Keep Alive Enable** to maintain reliable state through the `UDM-SE` firewall without manual port forwarding.
3. **Audio Codec & Quality Tuning:**
   * Prioritized **G.711 u-law (`PCMU`)** as the preferred codec for uncompressed toll-quality voice over fiber WAN, with **G.722** enabled where supported.
   * Disabled unused legacy low-bitrate codecs to prevent unexpected transcoding.
4. **E911 & Call-Flow Validation:**
   * Registered and verified the physical street address for E911 dispatch on the active DID.
   * Tested inbound/outbound call routing, caller ID presentation, DTMF (`RFC 2833`) tone recognition, and hold/transfer behavior.

---

## Sanitization Notice

All SIP server hostnames, sub-account usernames, passwords, DIDs, and internal IP addresses have been omitted or replaced with documentation placeholders.

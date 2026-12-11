# Workstation Hardware Upgrade (HP Pavilion 590-p0066)

Component-level hardware upgrade log, thermal/power verification, and OS deployment notes for transforming an OEM prebuilt desktop into a production and homelab workstation.

---

## Upgrade Summary

| Subsystem | Original Stock Spec | Upgraded Configuration |
| :--- | :--- | :--- |
| **Processor (CPU)** | OEM base processor | **Intel Core i7-9700** (8 cores / 8 threads, up to 4.70 GHz, 65W TDP) |
| **Memory (RAM)** | 8 GB DDR4 (single module) | **24 GB+ DDR4** (added 16 GB DDR4 module) |
| **Primary Storage** | OEM storage | **Seagate IronWolf 525 500 GB NVMe M.2 SSD** |
| **Graphics (GPU)** | Integrated UHD Graphics | **NVIDIA Quadro P400** (multi-display workstation output) |
| **Operating System** | OEM Windows 10 Home | **Windows 11 Pro** (clean installation on NVMe) |

---

## Installation & Validation Notes

1. **CPU Swap (`Intel Core i7-9700`):**
   * Verified motherboard socket (`LGA 1151`, 300-series chipset) compatibility and 65W TDP envelope within the OEM power supply and cooling limits.
   * Cleaned heatsink contact surface, applied fresh thermal paste, and verified idle/load core temperatures under sustained multi-core workloads.
2. **Memory Expansion (`+16 GB DDR4`):**
   * Installed an additional 16 GB DDR4 DIMM alongside existing memory to eliminate paging bottlenecks during multi-track audio editing, browser-heavy management, and local tooling.
   * Verified full capacity recognition and stability in BIOS and Windows Task Manager.
3. **NVMe Storage & Clean OS Deployment:**
   * Installed the **Seagate IronWolf 525 500 GB NVMe SSD** in the motherboard M.2 slot for high-endurance read/write performance.
   * Performed a clean installation of **Windows 11 Pro**, updated chipset and graphics drivers, and verified PCIe link speed and SMART health metrics.

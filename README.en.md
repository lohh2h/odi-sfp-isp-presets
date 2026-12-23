<p align="center">
  <a href="README.md" title="Português"><img src="https://flagcdn.com/32x24/br.png" alt="BR" width="32" height="24"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="README.en.md" title="English"><img src="https://flagcdn.com/32x24/us.png" alt="US" width="32" height="24"></a>
</p>

# ODI SFP Stick — Custom Web UI & Community ISP Presets

A community-driven project providing a **modern, responsive Web UI (Portuguese & English)** along with a **collaborative GPON/XPON ISP preset catalog** (VLAN, Priority, Multicast, PPPoE/IPoE/Bridge, MTU, OLT Mode, and DNS) for the **ODI DFP-34X-2C2 SFP Stick**.

> [!IMPORTANT]
> **Development Notice (Open Source):** This project is under active development. Some features may still be incomplete or have bugs in specific OLT/ISP setups. **The source code is fully open** — if you find an issue, miss a feature, or want to help improve the UI or presets, feel free to open an **Issue** or submit a **Pull Request**!

> [!NOTE]
> **Firmware Base:** This Web UI is built on top of the open-source **[ODI-OSS (AndreZiviani/odi-oss)](https://github.com/AndreZiviani/odi-oss)** firmware image, keeping its reliable foundation while adding a redesigned interface and extra day-to-day tools.

---

## Key Changes & Added Features
- **Modern Responsive UI:** redesigned interface with **Dark Mode (default)** and **Light Mode**, automatically adapting to desktop, tablet, and mobile screens.
- **Portuguese (PT-BR) & English (EN):** instant language switcher in the top bar with local persistence.
- **Interactive Network Map:** live GPON status (`O5`, `O3`, `LOS`), animated traffic flow (Download/Upload), and quick access to VLANs, SFP Host Port, Telephony, and Flash Slots.
- **OLT VLAN Scan (OMCI):** dedicated modal to scan, rename, and apply VLANs provisioned via OMCI (`ME 84` / `ME 171`).
- **Community ISP Presets:** ready-to-use profiles (Vivo 1/2, Oi Fibra / V.tal, TIM, Claro, and regional ISPs) synced directly from this GitHub repository.
- **Complete Advanced Configuration:**
  - **XPON & OMCI:** XPON Registration, OMCI Capability (`Equipment ID`, `Vendor Product Code`, `OMCC Version`), GPON CTC (`LOID`), OLT Services, Data Path Topology, and MIB Browser.
  - **Expanded OLT Compatibility:** presets for Huawei, Nokia/Alcatel, ZTE, FiberHome, Datacom, Intelbras/Parks, C-Data/VSol/BDCOM, and Calix/Adtran.
  - **Network & DNS:** Bridge, IPoE (DHCP), PPPoE, Dynamic/Static IP, MAC Clone, and IPv4/IPv6 DNS presets (Cloudflare, Google, Quad9, AdGuard, OpenDNS).
  - **TR-069 (CWMP) & System:** full TR-069/ACS client settings (or ISP OLT remote management block), Dual-Slot firmware management, and Safe Mode (Rollback).

---

## Interface Preview

### Login Page
![Login Page](docs/preview_login.png)

### Network Map
![Network Map](docs/network_map_v2.png)

### Status Dashboard (IPv4 / IPv6 & 2.5G / SerDes)
![Status](docs/preview_status.png)

### XPON WAN Configuration
![XPON WAN](docs/xpon_wan_clean.png)

### Community ISP Presets
![ISP Logos](docs/preview_presets_logos.png)

![Presets](docs/preview_presets.png)

---

## How to Sync Presets in the Web UI
Open **Advanced → Network → XPON WAN** and click **↻ Sync GitHub**.  
Updated presets are fetched directly from:
```text
https://raw.githubusercontent.com/lohh2h/odi-sfp-isp-presets/main/presets.json
```

## Installation on the SFP Stick
Production files (no simulator) are located in `ui/`:
- `ui/index.html` → `/etc/confd/index.html`
- `ui/login.html` → `/etc/confd/login.html`

```bash
# 1. Backup original files
ssh root@192.168.1.1 "cp /etc/confd/index.html /etc/confd/index.html.bak && cp /etc/confd/login.html /etc/confd/login.html.bak"

# 2. Upload the new Web UI
scp ui/index.html ui/login.html root@192.168.1.1:/etc/confd/
```

---

## How to Contribute
1. **Add your ISP or region to `presets.json`:** open a **Pull Request** or an **Issue**.
2. **Improve the UI or fix bugs:** fork the repository and submit a **Pull Request**.

> [!WARNING]
> **Privacy:** Never submit personal credentials or identifiers (real GPON SN, personal MAC, or private PPPoE username/password). Only share generic ISP defaults.

---

## Credits
- Open-source base firmware **ODI-OSS** for the **ODI DFP-34X-2C2 GPON SFP Stick** (Linux 6.18, own drivers and userland): **[AndreZiviani/odi-oss](https://github.com/AndreZiviani/odi-oss)**

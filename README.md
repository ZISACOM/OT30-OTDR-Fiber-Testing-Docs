# ZISACOM OT30 — Multifunction OTDR Fiber Testing Guide

Technical documentation, FTTx link certification tips, and field troubleshooting workflows for the **ZISACOM OT30** handheld OTDR fiber optic tester.

---

## Key Field Testing Applications

- **FTTH / PON Link Verification**: Measure end-to-end fiber length, splice loss, connector loss, and return loss across GPON and XGS-PON networks.
- **Fault & Macrobend Localization**: Rapidly pinpoint fiber breaks, pinched tight-buffered cables, dirty ferrules, and high-loss mechanical splices.
- **All-in-One Field Workflow**: Combines OTDR, Visual Fault Locator (VFL), Optical Power Meter (OPM), and Optical Light Source (OLS) capabilities for field engineers.

---

## Quick Optical Reference (FTTH / PON)

| Parameter | Typical Field Target | Notes |
| :--- | :--- | :--- |
| **GPON / XGS-PON Rx Power** | `-8 dBm` to `-25 dBm` | Check ONU/ONT margin before blaming upper layers |
| **Fusion Splice Loss** | `≤ 0.05 dB` | High splice spikes indicate poor cleave or contamination |
| **Connector Loss (SC/APC or SC/UPC)** | `≤ 0.30 dB` | Never mate **SC/APC (green)** with **SC/UPC (blue)** |
| **Wavelengths** | `1310 nm / 1550 nm` (1625 nm live) | Use filtered live-testing port when testing active PON links |

---

## Resources & Links

- 🌐 **Official Website**: [www.zisacom.com](https://www.zisacom.com/)
- 📺 **YouTube Field Demos**: [ZISACOM Official Channel (@zisacom)](https://www.youtube.com/@zisacom)
- 📧 **Technical Support & Datasheets**: `info@zisacom.com`

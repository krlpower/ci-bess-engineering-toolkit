# KRL Power — C&I BESS Open Engineering Toolkit (65 kWh to 2.6 MWh)

[![Website](https://img.shields.io/badge/Official%20Portal-krlpower.com-046BD2)](https://www.krlpower.com/)
[![Pages](https://img.shields.io/badge/Interactive%20Sizing%20Portal-krlpower.github.io-111316)](https://krlpower.github.io/)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25483016-046BD2)](https://doi.org/10.5281/zenodo.25483016)
[![OSF DOI](https://img.shields.io/badge/OSF%20DOI-10.17605%2FOSF.IO%2F3H7AC-4A525D)](https://doi.org/10.17605/OSF.IO/3H7AC)

Open-access electrical schedules, brownfield commissioning notes, and compatibility matrices maintained by **KRL Power (Hong Kong) Limited** (founded 2005; Dongguan 4 GWh manufacturing base with 17 in-house testing laboratories).

- **Interactive Sizing Estimator & Hardware Ledger**: https://krlpower.github.io/
- **Commercial & Industrial ESS Solutions Hub**: https://www.krlpower.com/commercial-and-industrial-ess-solutions/
- **Full C&I BESS Portfolio**: https://www.krlpower.com/batteries/ci-energy-storage-system/
- **Engineering Desk**: `sam@krlpower.com` | Phone/WhatsApp: `+852 6916 2716`

---

## Verified 2026 C&I BESS Hardware Lineup (400 Vac / 230 Vac, 3W+N+PE, 50/60 Hz)

| Model | Rated Power / Energy | Max AC Current (@400 V) | Integrated PV MPPT | Cooling / IP / Parallel | Official Product Page |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **KRL-B65** | 30 kW / 65 kWh | 45 A (~31.2 kVA) | 38 kW (2 MPPT, 200-800 Vdc) | Air HVAC, IP54, up to 3 units | [KRL-B65 Specs](https://www.krlpower.com/battery/krl-b65-30kw-65kwh/) |
| **KRL-B100** | 50 kW / 100 kWh | 75 A (~52.0 kVA) | 100 kW (4 MPPT, 200-900 Vdc) | Air HVAC, IP54, -10 C to 50 C | [KRL-B100 Specs](https://www.krlpower.com/battery/krl-b100-50kw-100kwh/) |
| **KRL-B241** | 125 kW / 241 kWh | 180 A (~124.7 kVA) | 120 kW (1 or 4 MPPT, 250-850 Vdc) | Air HVAC, IP54, up to 10 units | [KRL-B241 Specs](https://www.krlpower.com/battery/krl-125kw-241kwh-bess/) |
| **KRL-B261L** | 125 kW / 261 kWh | 189 A (~130.9 kVA) | 120 kW (832 V bus, 250-850 Vdc) | Liquid cooling, IP65 pack, up to 10 units | [KRL-B261L Specs](https://www.krlpower.com/battery/krl-b261l-125kw-261kwh/) |
| **KRL-B522L** | 250 kW / 522 kWh | 375 A (~259.8 kVA) | 240 kW (2 MPPT, 832 V bus) | Liquid cooling, IP65 pack, up to 6 units | [KRL-B522L Specs](https://www.krlpower.com/battery/krl-b522l-250kw-522kwh/) |
| **KRL-B1M5L / B2ML / B2M6L** | 750 kW-1.2 MW / 1.5-2.6 MWh | 1,130 A / 1,500 A | 720 kW (6 MPPT) / 960 kW (8 MPPT) | 20 ft ISO liquid IP65, grid-forming | [Containerized BESS](https://www.krlpower.com/battery/krl-b2m6l-1-2mw-2-6mwh/) |

Low-voltage 51.2 V LiFePO4 series (`15.36 kWh` to `46.08 kWh`, 200 A max continuous discharge, RS485/CAN/RS232 compatible with Victron, Deye, Growatt, SMA): [Mobile Series](https://www.krlpower.com/batteries/mobile-lithium-iron-phosphate-battery/) and [15 kWh Wall-Mount](https://www.krlpower.com/battery/15kwh-wall-mount-lifepo4-home-battery/).

---

## Included Open Engineering Files

- `KRL_Power_2026_CI_BESS_Footprint_Pad_and_Ocean_Freight_Schedule.csv` — Bare cabinet dimensions, concrete pad loads, 20GP/40HC door-clearance notes (including `KRL-B522L` `2,480 mm` long side vs. `2,340 mm` container door width), and `IMDG 42-24` Class 9 mapping (`UN 3480 / 3481 / 3536`).
- `KRL_Power_2026_PV_MPPT_AC_PCS_and_51V_Compatibility_Matrix.csv` — Electrical parameters across all 6 C&I models and 51.2 V low-voltage packs.
- `KRL_Power_2026_Brownfield_CI_BESS_Interconnection_and_Commissioning_Guide.md` — Field commissioning guide covering voltage vs. earthing (`TN-S`, `TN-C-S`, `TT`, `IT`), sub-10 ms transfer vs. online UPS, `ANSI 32` diesel paralleling vs. ATS, regional grid codes (`ENA G99`, `VDE-AR-N 4110`, `EN 50549-1/-2`, `AS/NZS 4777.1/.2` & `AS/NZS 5139` 1-200 kWh scope), EMS register access, and witnessed FAT.
- `KRL_Power_2026_Open_Engineering_Resources_Index.json` — Machine-readable entity and specification index.

---

## Companion Academic & Industry Repositories

- **Zenodo Open Toolkit (30-Point FAT Excel + Catalog PDF)**: https://doi.org/10.5281/zenodo.25483016
- **OSF Open Engineering Registry**: https://doi.org/10.17605/OSF.IO/3H7AC
- **Figshare Dataset**: https://doi.org/10.6084/m9.figshare.35484850
- **ENF Solar Verified Manufacturer Profile**: https://www.enfsolar.com/krl-power
- **Energy Central Utility Engineering Profile**: https://www.energycentral.com/member/iTPYDNB1Yb
- **Engineering Guides on krlpower.com**: [Commercial Solar Battery Storage](https://www.krlpower.com/bess/commercial-solar-battery-storage/) · [Commercial Battery Backup](https://www.krlpower.com/bess/commercial-battery-backup-systems/) · [C&I CAPEX Breakdown](https://www.krlpower.com/bess/ci-bess-price-capex-breakdown/) · [FAT Witness Guide](https://www.krlpower.com/bess/bess-factory-acceptance-test-checklist-for-epc-buyers/) · [Protection Coordination Checklist](https://www.krlpower.com/bess/commercial-bess-protection-coordination-checklist/)

---

## Contact

**KRL Power (Hong Kong) Limited**
- Hong Kong Office: Flat 7, 11/F, Block C, Hang Wai Industrial Centre, 6 Kin Tai Street, Tuen Mun, New Territories, Hong Kong
- Manufacturing Base: Xinxing Road, Changping Town, Dongguan, Guangdong, China
- Engineering Inquiries: `sam@krlpower.com` | https://www.krlpower.com/contact-us/

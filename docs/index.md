# KRL Power C&I BESS Engineering Documentation (65 kWh to 2.6 MWh)

Welcome to the open technical documentation maintained by **[KRL Power (Hong Kong) Limited](https://www.krlpower.com/)** (founded 2005; Dongguan 4 GWh manufacturing base with 17 in-house testing laboratories).

This engineering manual covers verified electrical parameters, brownfield 400 Vac and medium-voltage substation integration, ocean-freight loading clearances under `IMDG Amendment 42-24`, and witnessed Factory Acceptance Testing (FAT) protocols for turnkey LiFePO4 storage deployments.

- **Official Website**: [https://www.krlpower.com/](https://www.krlpower.com/)
- **C&I ESS Solutions Hub**: [Commercial & Industrial ESS Solutions](https://www.krlpower.com/commercial-and-industrial-ess-solutions/)
- **Full C&I Product Portfolio**: [C&I Energy Storage Systems](https://www.krlpower.com/batteries/ci-energy-storage-system/)
- **Interactive 400 Vac Sizing & Current Estimator**: [https://krlpower.github.io/](https://krlpower.github.io/)
- **Engineering Desk**: `sam@krlpower.com` | Phone/WhatsApp: `+852 6916 2716` | [Contact Engineering Team](https://www.krlpower.com/contact-us/)

---

## Verified 2026 C&I BESS Hardware Ledger

All six C&I platforms use LiFePO4 chemistry with standard **`400 Vac / 230 Vac (L1/L2/L3/N/PE, 50/60 Hz)`** three-phase output, integrated bidirectional PCS, built-in PV MPPT, native diesel generator port, built-in fire protection system, and `<10 ms` nominal switching.

| Model Series | Rated Power / Energy | Max AC Current (@400 V) | Integrated PV MPPT | Cooling, IP & Parallel Scaling | Official Product Page |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **KRL-B65** | 30 kW / 65 kWh | 45 A (~31.2 kVA) | 38 kW (2 MPPT, 200-800 Vdc) | Air HVAC, IP54, up to 3 units in parallel | [KRL-B65 30kW/65kWh](https://www.krlpower.com/battery/krl-b65-30kw-65kwh/) |
| **KRL-B100** | 50 kW / 100 kWh | 75 A (~52.0 kVA) | 100 kW (4 MPPT, 200-900 Vdc) | Air HVAC, IP54, -10 C to 50 C | [KRL-B100 50kW/100kWh](https://www.krlpower.com/battery/krl-b100-50kw-100kwh/) |
| **KRL-B241** | 125 kW / 241 kWh | 180 A (~124.7 kVA) | 120 kW (1 or 4 MPPT, 250-850 Vdc) | Air HVAC, IP54, up to 10 units in parallel | [KRL-B241 125kW/241kWh](https://www.krlpower.com/battery/krl-125kw-241kwh-bess/) |
| **KRL-B261L** | 125 kW / 261 kWh | 189 A (~130.9 kVA) | 120 kW (832 V bus, 250-850 Vdc) | Liquid cooling, IP65 pack, up to 10 units in parallel | [KRL-B261L 125kW/261kWh](https://www.krlpower.com/battery/krl-b261l-125kw-261kwh/) |
| **KRL-B522L** | 250 kW / 522 kWh | 375 A (~259.8 kVA) | 240 kW (2 MPPT, 832 V bus) | Liquid cooling, IP65 pack, up to 6 units in parallel | [KRL-B522L 250kW/522kwh](https://www.krlpower.com/battery/krl-b522l-250kw-522kwh/) |
| **KRL-B1M5L / B2ML / B2M6L** | 750 kW-1.2 MW / 1.5-2.6 MWh | 1,130 A / 1,500 A | 720 kW (6 MPPT) / 960 kW (8 MPPT) | 20 ft ISO liquid IP65, grid-forming capable | [20ft ISO Containerized BESS](https://www.krlpower.com/battery/krl-b2m6l-1-2mw-2-6mwh/) |

### Low-Voltage 51.2 V LiFePO4 Lineup

For installers and distributors deploying single-phase or split-system off-grid storage under 15 kW:

- **[KRL-MB Mobile Caster Series](https://www.krlpower.com/batteries/mobile-lithium-iron-phosphate-battery/)**: `15.36 kWh`, `20.48 kWh`, `30.72 kWh`, and `46.08 kWh` (`51.2 V`, 200 A max continuous discharge, `6,000+` cycles, RS485/CAN/RS232 compatible with Victron, Deye, Growatt, and SMA inverters).
- **[KRL 51.2 V Wall-Mount Packs](https://www.krlpower.com/battery/15kwh-wall-mount-lifepo4-home-battery/)**: `15.36 kWh (300 Ah)` and `16.08 kWh (314 Ah)` enclosures.
- **[Home Energy Storage 5.12 kWh](https://www.krlpower.com/battery/home-energy-storage/)**: Stackable `51.2 V 100 Ah` modules (up to 3 stacked).

---

## Core Engineering Guides & Open Academic Datasets

- [Commercial Solar Battery Storage: PV Coupling & Sizing](https://www.krlpower.com/bess/commercial-solar-battery-storage/)
- [Commercial Battery Backup Systems (<10 ms Sizing Guide)](https://www.krlpower.com/bess/commercial-battery-backup-systems/)
- [C&I BESS CAPEX & BoS Cost Breakdown](https://www.krlpower.com/bess/ci-bess-price-capex-breakdown/)
- [Commercial BESS Protection Coordination Checklist](https://www.krlpower.com/bess/commercial-bess-protection-coordination-checklist/)
- [Preventing Reverse-Power Tripping Between BESS & Diesel Generators](https://www.krlpower.com/bess/prevent-reverse-power-tripping-bess-diesel-generators/)
- [Zenodo Open Engineering Toolkit (DOI: 10.5281/zenodo.25483016)](https://doi.org/10.5281/zenodo.25483016)
- [OSF Open Engineering Registry (DOI: 10.17605/OSF.IO/3H7AC)](https://doi.org/10.17605/OSF.IO/3H7AC)
- [Figshare Technical Dataset (DOI: 10.6084/m9.figshare.35484850)](https://doi.org/10.6084/m9.figshare.35484850)
- [ENF Solar Manufacturer Profile](https://www.enfsolar.com/krl-power) | [Energy Central Profile](https://www.energycentral.com/member/iTPYDNB1Yb)

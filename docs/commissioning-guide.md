# KRL Power 2026 Brownfield C&I BESS Interconnection, Protection & Commissioning Reference

**Published by:** KRL Power (Hong Kong) Limited (Founded 2005)  
**Hong Kong Office:** Flat 7, 11/F, Block C, Hang Wai Industrial Centre, 6 Kin Tai Street, Tuen Mun, New Territories, Hong Kong  
**Manufacturing Base:** Xinxing Road, Changping Town, Dongguan, Guangdong, China  
**Direct Engineering Desk:** sam@krlpower.com | WhatsApp / Tel: +852 6916 2716  
**Official Hub:** [Commercial & Industrial ESS Solutions](https://www.krlpower.com/commercial-and-industrial-ess-solutions/)

---

## 1. End-of-Life (EOL) Usable Energy Sizing Discipline

Commercial battery energy storage proposals should be normalized to End-of-Life (EOL) AC energy delivered at the point of interconnection rather than Beginning-of-Life (BOL) DC nameplate kWh:

`E_nominal_kWh = E_required_AC_kWh / (Usable_DoD * AC_Discharge_Efficiency * EOL_SOH)`

Using an illustrative baseline of 90% usable Depth of Discharge (DoD), 92% one-way AC discharge efficiency, and 80% EOL State of Health (SOH) produces a `0.6624` sizing factor. Project engineers adjust this factor to contractual warranty SOH, reserve SOC policies, and auxiliary HVAC/pump loads.

- [Full C&I Sizing & Coupling Reference](https://www.krlpower.com/bess/commercial-solar-battery-storage/)
- [Commercial Building Electrical & Code Checklist](https://www.krlpower.com/bess/battery-storage-commercial-buildings/)
- [Turnkey C&I CAPEX & Pricing Cost Layers](https://www.krlpower.com/bess/ci-bess-price-capex-breakdown/)

## 2. Bus Voltage, Site Earthing & Grid-Code Pre-PO Verification

1. **Non-400V Feeders:** Verify PCS operating voltage range and native-voltage configurations on 440 V, 480 V, 600 V, or 690 V industrial buses; specify a suitably rated step-up, step-down, or isolation transformer inside the approved Single-Line Diagram (SLD) where conversion is required.
2. **Independent Earthing Audit:** Assess TN-S, TN-C-S, TT, and IT earthing architectures independently of nominal bus voltage. Even a 400 Vac industrial site may run an IT earthing system (isolated from earth or high-impedance grounded) requiring insulation monitoring devices (IMD) and verified grid-connected plus islanded PCS earthing compatibility.
3. **Regional Grid Codes & Standards:** Confirm applicable utility approvals before PO release, including ENA G99 (Great Britain), VDE-AR-N 4110 (German MV connections), EN 50549-1 / EN 50549-2 (European LV/MV distribution, subject to national implementation), AS/NZS 4777.1 & 4777.2 (Australia/New Zealand), and AS/NZS 5139 applicability boundaries (standard 1-200 kWh scope; larger systems require project-specific electrical and fire-authority assessment).

- [Brownfield Commercial Retrofit Checklist](https://www.krlpower.com/bess/bess-retrofit-integration-checklist-for-commercial-sites/)
- [Australia AS/NZS 5139 & 4777 C&I Guide](https://www.krlpower.com/bess/commercial-battery-storage-australia-as-nzs-5139/)
- [Europe & UK G99 / VDE Grid Code Guide](https://www.krlpower.com/bess/commercial-battery-storage-business-europe-uk/)

## 3. Diesel Generator Reverse-Power Protection & Backup Transfer Boundaries

- **Paralleling vs. Non-Paralleling ATS:** Where BESS operates in parallel with legacy diesel generators, verify dedicated generator-controller synchronization, ANSI Device 32 directional active-power (reverse-power) protection, CT polarity, pickup thresholds, trip delays, and minimum genset loading (typically >=30%). For non-paralleling ATS architectures, verify source interlocks and transfer sequencing independently.
- **Backup Transfer Waveforms:** Published <10 ms switching on KRL C&I systems falls within a single AC cycle (20 ms at 50 Hz; 16.67 ms at 60 Hz). Validate measured transfer waveforms against PLC, CNC, and VFD ride-through limits during FAT/SAT, specifying an external STS where required or a dedicated online double-conversion UPS for zero-interruption loads.

- [Commercial Battery Backup (<10ms) Sizing Guide](https://www.krlpower.com/bess/commercial-battery-backup-systems/)
- [Prevent Diesel Reverse-Power Tripping (ANSI 32)](https://www.krlpower.com/bess/prevent-reverse-power-tripping-bess-diesel-generators/)
- [Diesel Generator Alternative Runtime & Fuel Math](https://www.krlpower.com/bess/diesel-generator-alternative/)

## 4. Low-Voltage 51.2V (16S) vs. Three-Phase 400V C&I Stepping Point

Single-phase residences and light backup loads below ~15 kW suit 51.2 V (16S LiFePO4) packs paired with closed-loop CAN/RS485 hybrid inverters (e.g., Deye, Victron, Growatt, SMA). Commercial sites with 3-phase motor loads, >=20 kW peaks, or >50 kWh daily cycling step up to factory-integrated 400/230 Vac cabinets (`KRL-B65` through `KRL-B2M6L`).

- [48V / 51.2V Voltage Chart (13S NMC vs. 15S & 16S LiFePO4)](https://www.krlpower.com/bess/48v-lithium-battery-voltage-chart-13s-nmc-15s-16s-lifepo4/)
- [Deye Battery Lineup vs. 51.2V Alternatives](https://www.krlpower.com/bess/deye-battery-alternatives-compatibility/)
- [Tesla Powerwall Competitors & 51.2V LFP Options](https://www.krlpower.com/bess/tesla-powerwall-competitors-alternatives/)
- [Best Solar Battery Systems 2026 (Residential to C&I)](https://www.krlpower.com/bess/best-solar-battery-systems-2026/)

## 5. Witnessed FAT, Ocean Freight (IMDG 42-24) & Site Prep

Define FAT duration, sampling scope, rated-power operating conditions, cell temperature-delta logging (<=3C on liquid-cooled units), insulation testing, liquid-loop pressure checks (where applicable), fire-interlock verification, and local Modbus register access before contract signature. Confirm UN 38.3 test summaries and Class 9 dangerous goods classification (UN 3480, UN 3481, or UN 3536 under IMO Special Provision 389 for qualifying cargo transport units) under IMDG Code Amendment 42-24 (mandatory since January 1, 2026).

- [BESS FAT Witness Checklist for EPC Buyers](https://www.krlpower.com/bess/bess-factory-acceptance-test-checklist-for-epc-buyers/)
- [UN 3536 & IMDG 42-24 Ocean Shipping Guide](https://www.krlpower.com/bess/bess-un3536-battery-energy-storage-shipping/)
- [NFPA 855 Setback Distances & Concrete Pad Guide](https://www.krlpower.com/bess/bess-nfpa-855-setback-distances-bess-pad/)
- [Direct C&I Product Portfolio](https://www.krlpower.com/batteries/ci-energy-storage-system/)

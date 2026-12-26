# Witnessed FAT & EPC Procurement Due Diligence Checklist

Before releasing manufacturing deposits or final shipment payments on a 65 kWh to 2.6 MWh commercial storage order, EPC engineers should lock four documented verification artifacts into the purchase order.

## 1. Incoming Cell BOM & Batch Traceability

"Grade-A" alone is not a standalone quality certification. Require:

- Named cell OEM identification in the project BOM
- Supplier Certificates of Analysis (CoA) and batch QR/barcode traceability
- Agreed incoming acceptance criteria covering **capacity, open-circuit voltage (OCV), internal resistance (IR), and self-discharge** under defined test conditions

## 2. Configuration-Specific Safety & Compliance Reports

Distinguish component records from system approvals:

- **System & Fire Propagation**: Applicable `UL 9540` system listings and `UL 9540A` thermal-runaway fire propagation reports (used alongside `NFPA 855` siting reviews)
- **Stationary Battery Safety**: `IEC 62619` and `UL 1973`
- **Market & Transport**: `CE` conformity documentation and `UN 38.3` transport test summaries

## 3. EMS Register Access & Local Dispatch Permissions

Distinguish physical ports (`RS485/Wi-Fi` listed on `KRL-B261L` and `KRL-B522L` datasheets) from communication protocols (`Modbus TCP/IP`, `Modbus RTU over RS485`, `CAN bus`, and `API`). Specify upfront in the PO:

- Authorized read/write registers and full register maps
- Local operating and dispatch rights during cloud disconnection
- Command priority rules and any required gateways for `SunSpec`, `IEC 60870-5-104`, `IEC 61850`, `MQTT`, or `IEEE 2030.5`

## 4. Witnessed Factory Acceptance Testing (FAT) by Cooling Architecture

Define FAT duration, sampling scope, rated-power operating conditions, pass/fail thresholds, and buyer or third-party witness rights (`TÜV`, `SGS`, `BV`) **before contract signature**:

- **All C&I Models**: Rated-power thermal run, usable AC energy measurement, insulation testing, emergency-stop hardwired contactor drop-out, fire-alarm interlock shutdown, `<10 ms` grid-loss transfer waveform logging, and local Modbus register checks.
- **Liquid-Cooled Units (`KRL-B261L`, `KRL-B522L`, `KRL-B1M5L`, `KRL-B2ML`)**: Add closed-loop liquid-cooling pressure and leak verification and temperature-difference logging.
- **Air-Cooled Units (`KRL-B65`, `KRL-B100`, `KRL-B241`)**: Verify industrial HVAC airflow, intake filtration, and thermal control setpoints (no liquid loop).

---

## Downloadable Engineering Templates & Guides

- **Technical Guide**: [BESS Factory Acceptance Test Guide for EPC Buyers](https://www.krlpower.com/bess/bess-factory-acceptance-test-checklist-for-epc-buyers/)
- **Excel Download (Zenodo)**: [30-Point BESS FAT Witness Checklist (XLSX)](https://zenodo.org/records/25483016/files/KRL-Power-BESS-FAT-Witness-Checklist-2026.xlsx?download=1) (Record DOI: [10.5281/zenodo.25483016](https://doi.org/10.5281/zenodo.25483016))
- **Warranty & Procurement Guides**: [Commercial Battery Storage Warranty Checklist](https://www.krlpower.com/bess/commercial-battery-storage-warranty-checklist/) · [Tier-1 vs. Specialized C&I Manufacturers](https://www.krlpower.com/bess/bess-ci-bess-procurement-guide-tier-1-vs-oem/)
- **Request Written Review**: Contact `sam@krlpower.com` or submit project load profiles via [https://www.krlpower.com/contact-us/](https://www.krlpower.com/contact-us/) for an initial engineering response within 24 hours.

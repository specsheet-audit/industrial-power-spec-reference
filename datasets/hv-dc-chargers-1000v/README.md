# 100–1000 VDC Industrial High-Voltage 3-Phase AC/DC Battery Chargers (120 kW Class) — Cross-Brand Spec Audit

Verified: **2026-12-23** · Machine-readable CSV: [`specs.csv`](specs.csv) · Live HTML page: [View on GitHub Pages](https://specsheet-audit.github.io/industrial-power-spec-reference/hv-dc-chargers-1000v/)

## Three Critical Physics & Architecture Boundaries

1. **"100–1000 VDC" is an adjustable voltage window, NOT full constant power:** Every DC charger is bounded by both its power ceiling (`P_max`) and its current ceiling (`I_max`). For example, a `120 kW` charger capped at `395 A` (`SANDI SD1K120P`) can deliver at most **`39.5 kW` at `100 VDC`** (`100 V × 395 A`). Full `120 kW` is only physically achievable at or above its constant-power knee voltage **`V_knee = 120,000 / 395 ≈ 304 VDC`**. Always request the manufacturer's V–I / V–P derating curve for packs below 350 VDC.
2. **Why `3P + PE` (no neutral wire) matters at 100–120 kW:** Eliminating the neutral conductor avoids neutral-current overloading under grid unbalance, lowers four-core feeder copper cost, and allows operation on industrial 3-phase 3-wire delta/ungrounded-neutral factory grids across wide input windows (e.g., `260–530 VAC`).
3. **Three distinct product classes are often mixed in search results:**
   - **Class A — Modular EVSE Power Modules & Cabinets** (`Infypower`, `Sinexcel`, `UUGreenPower / Mida`): 30–40 kW hot-swappable SiC/LLC modules (`96%–97.3%` peak efficiency, UL/cTUVus/CE variants), built around EV fast-charging protocols (`CAN/OCPP/CCS`).
   - **Class B — Bidirectional Regenerative Lab/ATE Supplies** (`EA Elektro-Automatik / Tektronix`, `Chroma`): 0–1000/1200 VDC autoranging + grid-regenerative electronic load for R&D cell/pack cycling, at substantially higher CAPEX per kW.
   - **Class C — Standalone Unidirectional Industrial Battery Charger Cabinets** (`SANDI SD1K120P`): Floor-standing integrated industrial AC/DC cabinet (`100–1000 VDC`, `120 kW / 395 A`) targeting off-road EV, mining/marine pack charging, and BESS maintenance without paying for lab regeneration or building a custom EVSE rack.

---

## Cross-Brand Specification Matrix (120 kW / 1000 V Class)

| Brand & Model | Architecture Class | Rated Power | AC Input (Topology & Range) | DC Voltage Window | Max DC Current & Knee Voltage | Peak Efficiency | Hot-Swap Modular? | Enclosure & Ambient | Public Certifications & Key Limits | Primary Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Infypower** `REG1K0135G2` / `IDS120K3` | Class A: Modular EVSE (40 kW × 3 = 120 kW) | 40 kW/mod (120 kW cabinet) | `3P+PE`; `260–530 VAC` | `150–1000 VDC` | `133–135 A/mod` (`~400 A` @ 120 kW); CP `~300–1000 VDC` | `>=97.3%` (SiC G2); `>=95.8–96%` (G1) | **Yes** (hot-plug CAN parallel) | Air-cooled mod / IP54–IP55 cabinet; `-40°C to +75°C` (>55°C derate) | TUV CE, UL, cTUVus, KC, EMC Class B; bare modules need cabinet/controller integration | [Infypower](https://www.infypower.com/products/ev-charging-solution-ev-dc-charger-all-in-one-charger/178) |
| **Sinexcel** `SER100040K3B` / `120 kW` | Class A: Modular SiC EVSE (40 kW × 3 = 120 kW) | 40 kW/mod (120 kW cabinet) | `3P+PE` (or `3P+N+PE` cabinet); `268–525 VAC` | `50–1000 VDC` (mod) / `200–1000 VDC` (cabinet) | `133.3 A/mod`; CP `300–1000 VDC` | Up to `97.03%` (SiC 3-level LLC) | **Yes** (hot-swappable) | Air/liquid opt.; IP54/IP55 cabinet; `-40°C to +75°C` (mod) | CE / Eichrecht / UL regional variants; EVSE-oriented (CCS/CHAdeMO/OCPP) | [Sinexcel](https://www.sinexcel.com/) |
| **UUGreenPower / Mida** `UR100040-SW` | Class A: Modular EVSE (40 kW × 3 = 120 kW) | 40 kW/mod (`30 kW` UR100030 also common) | `3P+PE`; `260–530 VAC` (`304–456 V` full-power nom.) | `150–1000 VDC` | `133.3 A/mod`; CP `300–1000 VDC` typ. | `96.0%–96.5%` | **Yes** (hot-plug + backflow protection; CAN) | IP20 or IP65 air-duct mod (`<=16 kg`); `-40°C to +75°C` (>55°C derate) | CE / TUV / UL sub-models; raw modules need system integration; verify OEM vs. distributor rebrand | [UUGreenPower](https://www.uugreenpower.com/) · [Mida Power](https://www.midapower.com/three-phase-ev-charger/) |
| **EA Elektro-Automatik (Tektronix)** `EA-PSB 11000-80 4U` | Class B: Bidirectional Regenerative Lab Supply (30 kW × 4) | 30 kW/unit (parallel up to 64 units) | `3P+PE`; `380–480 VAC ±10%` (18 kW @ 208–240 V) | `0–1000 VDC` (autoranging) | `80 A/unit` (`320 A` @ 120 kW); full 30 kW `>=375 V` | `>96%` (source & grid sink) | Rack parallel master-slave (not field hot-swap EVSE) | 4U indoor 19-in rack (`~33–40 kg/unit`); `0°C to +50°C` | Lab CE/UL/CSA instrumentation compliance; high CAPEX; indoor lab temp range only | [Tektronix EA](https://www.tek.com/en/products/ea) |
| **Chroma** `62180D-1200` | Class B: Bidirectional Regenerative ATE Supply (18 kW × 7) | 18 kW/unit (parallel up to 540 kW) | `3Φ 3-wire + G`; `380–480 VAC ±10%` (67% @ 200–220 V) | `0–1200 VDC` | `55 A/unit` (scales in parallel); full 18 kW `>=~327 V` | `92%–93%` typical | Rack parallel master-slave | 3U indoor rackmount; lab/ATE ambient | Lab CE/UL ATE compliance; lower efficiency (`92–93%`) & high CAPEX vs. unidirectional chargers | [Chroma ATE](https://www.chromaate.com/en/index) |
| **SANDI Electric** `SD1K120P` | Class C: Standalone Unidirectional Industrial Cabinet | `120 kW` max | `3P+PE`; `260–530 VAC` (`380 V` nom., `240 A` max) | `100–1000 VDC` adjustable | `395 A` max (`1–395 A`); **full 120 kW `>=304 VDC`** (`39.5 kW` max @ 100 V) | `>=95%` at rated input (PF `>=0.99`; THDi `<=5%`) | **Confirm** internal module granularity & `N+1` hot-swap on RFQ | Indoor **IP20** steel cabinet (`550×602×930 mm`, `<=140 kg`); `<=80 dB(A)`; `-40°C to +75°C` (>55°C derate) | No downloadable UL/cTUVus or CE DoC PDF currently hosted on SKU page (confirm on RFQ); unidirectional only; IP20 indoor only (IP54 requires outdoor variant e.g. `SD1K200P`) | [SANDI SD1K120P](https://sandi-power.com/product/sd1k120p-120kw-3-phase-battery-charger/) · [Datasheet PDF](https://sandi-power.com/wp-content/uploads/2026/12/SANDI_SD1K120P_120kW_3-Phase_AC_DC_Battery_Charger_Datasheet_Rev_2026.12.pdf) |

---

## Documented Legacy Conflicts & Procurement Verification Checklist

- **SANDI `SD1K120P` legacy listing drift (`conflict_noted`):** Several legacy third-party B2B directory pages still display superseded lower current, efficiency, or `100 kW` ratings. The current official manufacturer specification and Rev 2026.12 Datasheet state **`120 kW`**, **`1–395 A`**, and **`>=95%`**.
- **Required RFQ confirmations before ordering `SD1K120P` (or any Class C cabinet):**
  1. Request the measured **V–I / V–P derating curve** if your battery pack discharges below `304 VDC` or your AC supply runs below `380 VAC`;
  2. Confirm whether **CAN bus BMS handshake** is included or optional (live spec table lists `RS485 (optional)`, while datasheet notes CAN/RS485 BMS interface);
  3. Confirm internal power-module granularity and whether **`N+1` hot-swappable redundancy** is standard or an ordered option;
  4. Request dated **CE DoC / EMC / safety test reports** (or regional UL/CSA path) matching the exact enclosure (`IP20` indoor vs. `IP54` outdoor).

---

*Relationship Disclosure: Maintained by `SpecSheet Audit`, an external technical documentation team that also provides documentation/marketing support to select manufacturers listed here (including Zhejiang Sandi Electric Co., Ltd.). All figures verified from public sources on 2026-12-23.*

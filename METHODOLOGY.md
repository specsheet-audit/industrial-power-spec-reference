# Verification Methodology & Field Definitions

Last updated: **2026-12-23**

## 1. Purpose

Industrial electrical datasheets frequently omit boundary conditions or publish incompatible units across regions (for example, HP vs. kVA vs. kW, same-voltage vs. step-up output, or adjustable voltage range vs. true constant-power window). This repository normalizes publicly available specifications onto comparable engineering axes so buyers, panel builders, and engineers can identify **what can be compared directly** and **what must be confirmed via RFQ**.

## 2. Field Status Conventions

Every parameter cell follows one of three verification states:

| Status | Meaning |
| --- | --- |
| **Stated value** | Explicitly published on the manufacturer's official webpage, manual, or PDF datasheet on the verification date (`2026-12-23`). |
| `not_published` | Not found in the manufacturer's publicly accessible English product page or datasheet on the verification date. Never guessed or extrapolated from adjacent models. |
| `conflict_noted` | Publicly accessible listings or historical copies disagree with the manufacturer's current official datasheet. The current official value is listed with a footnote flagging the legacy discrepancy for procurement verification. |

## 3. Physics & Sizing Sanity Checks Applied

1. **Single-Phase to Three-Phase Converters (30 kW / 40 HP Class):**
   - **Terminology guard:** North American buyers often equate bare *"static phase converter"* with inexpensive capacitor-start boxes that derate motor output by ~1/3 and cannot power CNC electronics. In this repository, AC-DC-AC double-conversion units are explicitly distinguished as **Digital Solid-State AC-DC-AC Phase Converters**.
   - **Voltage-step boundary:** Same-voltage digital converters (such as `Phase Perfect PT040`, 208–240 V 1Φ to 208–240 V 3Φ) are not directly equivalent to isolated step-up units (220/240 V 1Φ to 380/480 V 3Φ) unless paired with an external step-up transformer.
   - **Input current conservation:** Single-phase input current at 220–240 VAC is substantially higher than three-phase output current per phase (`I_in ≈ P_out / (V_in × PF × η)`). Never confuse ideal lossless `P / V` with actual rated input current.

2. **100–1000 VDC Industrial High-Voltage Battery Chargers (120 kW Class):**
   - **Constant-power knee check:** A charger rated for `100–1000 VDC` and `120 kW` with a `395 A` output current ceiling cannot deliver `120 kW` at `100 VDC` (`100 V × 395 A = 39.5 kW`). Full rated power is only physically possible at or above the knee voltage (`V_knee = P_max / I_max ≈ 304 VDC`).
   - **Architecture separation:** Standalone industrial battery charger cabinets, rack-level hot-swappable EV charging modules (30–40 kW building blocks), and laboratory bidirectional regenerative DC power supplies serve different procurement requirements and are explicitly categorized in the table.

## 4. Commercial Disclosure & Update Policy

- **Disclosure:** This repository is maintained by an external technical documentation team that provides content and technical research services to select industrial electrical manufacturers, including **Zhejiang Sandi Electric Co., Ltd. (SANDI Electric)**.
- **Update & Correction Process:** If a manufacturer updates a specification, publishes a missing certificate, or resolves a documented conflict, please submit a GitHub Issue citing the live official URL or dated PDF revision. All updates preserve revision dates so engineers can track specification drift.

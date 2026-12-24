# 30 kW / 40 HP Single-Phase to Three-Phase Converters — Cross-Brand Engineering Spec Audit

Verified: **2026-12-23** · Machine-readable CSV: [`specs.csv`](specs.csv) · Live HTML page: [View on GitHub Pages](https://specsheet-audit.github.io/industrial-power-spec-reference/single-to-three-phase-30kw/)

**2026-12-24 correction:** PT040 input, steady-state output and overload fields checked against the manufacturer manual; SDT-30KW source revision and input-current scope clarified. Other rows retain their original verification date.

## Why Bare "kW" or "HP" Comparisons Mislead Buyers

1. **Same-voltage vs. isolated step-up are not equivalent:** North American digital solid-state units like `Phase Perfect PT040` and rotary converters like `American Rotary AD40/ADX40` output the **same voltage** as their 208–240 V single-phase input. Running 380/400/480 V three-phase imported machinery from 220/240 V single-phase requires either an **external step-up transformer** or an **AC-DC-AC isolated step-up converter** (`Lingfran`, `ATO`, `SANDI SDT-30KW`).
2. **Terminology trap ("static phase converter"):** In North America, bare *"static phase converter"* refers to inexpensive capacitor-start boxes that drop running motor power by ~1/3 and cannot supply CNC controls. All solid-state units listed here are **Digital Solid-State AC-DC-AC / PWM** converters.
3. **Single-phase input current physics:** At 220 VAC single-phase, 30 kW output at 93% efficiency implies about **146.6 A** at unity input power factor (illustrative calculation, not a product rating). The `SDT-30KW` datasheet Rev. 2026.12 separately specifies `163.36 A` rated input at 220 VAC full load; the 240 VAC option does not have a published rated input current in that datasheet. Confirm the ordered configuration.
4. **Overload duration governs inductive motor starting:** Direct-on-line (DOL) compressors and pumps draw 5–7× locked-rotor current. A 150% for 1 s trip (`Lingfran`) vs. 150% for 5 s (`ATO`) vs. 150% for 10 s (`SANDI SDT-30KW`) vs. the duration-specific Class 4 output overload limits in Table 5 (`Phase Perfect PT040`) vs. mechanical flywheel inertia (`American Rotary ADX40`) yields very different real-world starting headroom.

---

## Cross-Brand Specification Matrix (30 kW / 40 HP Class)

| Brand & Model | Topology | Rated Power | 1Φ Input | 3Φ Output (Built-in Step-Up?) | Balance / THD | Efficiency | Overload / Starting | Enclosure & Temp | Public Certifications & Limits | Primary Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Phase Technologies** `Phase Perfect PT040` | Digital Solid-State (regenerative PWM) | 40 HP / 54 kVA | 187–260 VAC; `225 A` max AC input (Table 2); see manual Table 6 for model-specific branch-circuit protection | Matches input (No built-in 480 V step-up); `130 A` max steady-state output (Table 2) | Balance `<2%` (`<1%` typ.); input THD `<2%`; PF `0.99` | `~98.7%` typical | Class 4 output overload; see Table 5 for duration-specific limits | NEMA 1 (NEMA 3R opt.); standby `~190 W` | North American UL/CSA ecosystem (verify exact listing in manual); higher CAPEX; same-voltage only | [Phase Technologies](https://www.phasetechnologies.com/products/phase-converters/phase-perfect) · [Manual PDF](https://www.phasetechnologies.com/downloads/Manual_PT_Gen4_62e90e1848.pdf) |
| **American Rotary** `AD40 / ADX40` | Rotary + MicroSmart controller (Baldor idler) | 40 HP (`112 A` max run) | 208–250 VAC (min. `125 A` breaker) | Matches input (No built-in 480 V step-up) | `0–5%` voltage balance | `>98%` @ 0.9 PF (`~1.20 kW` idle loss) | `AD40`: 20 HP (`56 A`) start; `ADX40` adds CTR for hard starts | NEMA 1 indoor; `~368 lbs`; 1750 RPM idler noise | US industrial panel compliance (confirm UL listing); continuous idle loss & rotating maintenance; same-voltage only | [American Rotary](https://www.americanrotary.com/) |
| **Lingfran** `30 kVA / 30 kW` | AC-DC-AC IGBT/SPWM + isolation transformer | 30 kVA / 30 kW | 220/230/240 VAC ±15% | 380/400/415/440/480 VAC 3Φ+N+PE (**Yes**, built-in isolation) | Pure sine; THD `<2%–3%` (linear) | `>=90%–95%` | `120%` 10 s; `150%` 1 s; `>200%` instant trip | IP20 (IP54 opt.); `-10°C to +45°C`; dB `not_published` | CE stated (confirm DoC/test report per order; no NRTL stated); short `150%/1 s` surge window for DOL motors | [Lingfran](https://www.lingfran.com/) |
| **ATO** `30 kW / 40 HP` | AC-DC-AC low-frequency transformer / SPWM | 30 kW / 40 HP | 220/230/240 VAC (custom) | 220/380/400/415/440/480 VAC (**Yes**, built-in isolation) | Pure sine; THD `<=3%` (linear) | `>=93%–94%` | `150%` for 5 s (power converter profile) | IP20 indoor; `-10°C to +40°C`; `<=2000 m` | CE on catalog listings (verify SKU-specific factory datasheet & DoC); specs vary by OEM build | [3phconverter / ATO](https://www.3phconverter.com/) |
| **SANDI Electric** `SDT-30KW` | AC-DC-AC SVPWM + low-frequency isolation transformer | 30 kW (40 HP equiv.) | 220 VAC std (`163.36 A` rated input at full load); 110–240 VAC opt. (confirm input current for ordered variant) | 380 VAC ±3% std (`45.45 A/ph`, 3Φ 4-wire; 400–480 V opt.) (**Yes**, 2500 VAC 1 min) | Pure sine; THD `<3%` (linear); PF `0.99`; CF `3:1` | `>93%` | `150%` for 10 s | IP20 indoor; `-15°C to +45°C`; `<70 dB`; dims/weight `not_published` | EN 61000-6-4:2007+A1:2011 / 6-2 / 3-12 / 3-11; historical ref EN 60950-1 (superseded — confirm DoC on RFQ; **no UL/CSA NRTL listing**) | [SANDI SDT-30KW](https://sandi-power.com/product/sdt-30kw/) · [Datasheet PDF](https://sandi-power.com/wp-content/uploads/2026/11/SANDI-SDT-30KW-Single-to-Three-Phase-Converter-Datasheet.pdf) |

---

## Documented Legacy Conflicts & Procurement Verification Checklist

- **SANDI `SDT-30KW` legacy listing drift (`conflict_noted`):** Older third-party distributor pages still circulate `+55°C` max ambient, `<40 dB` noise, and bare CE claims referencing superseded `EN 60950-1`. The current manufacturer page and Rev. 2026.12 PDF specify **`-15°C to +45°C`**, **`<70 dB`**, **`EN 61000-6-4:2007+A1:2011`**, and advise confirming current project DoC and cabinet dimensions/weight on RFQ.
- **When to pick which architecture:**
  - **208–240 V North American CNC / AHJ-inspected shop:** `Phase Perfect PT040` (highest efficiency ~98.7%, <1–2% balance, regenerative, UL/CSA ecosystem) or `American Rotary AD40/ADX40` (lower upfront cost if 1.2 kW idle loss and idler noise are acceptable).
  - **Single-phase 220/240 V to 380/400/480 V 3Φ 4-wire step-up without external transformer (outside NRTL-mandatory AHJs):** Isolated AC-DC-AC converters (`Lingfran`, `ATO`, `SANDI SDT-30KW`); compare actual `150%` overload duration (`1 s` vs. `5 s` vs. `10 s`) and request current test reports before ordering.
  - **Single 3-phase motor only (no mixed CNC/control panel loads):** A properly derated single-phase-input VFD is usually cheaper and gives soft-start control, but cannot act as a general 3-phase bus for multi-motor panels.

---

*Relationship Disclosure: Maintained by `SpecSheet Audit`, an external technical documentation team that also provides documentation/marketing support to select manufacturers listed here (including Zhejiang Sandi Electric Co., Ltd.). All figures verified from public sources on 2026-12-23.*

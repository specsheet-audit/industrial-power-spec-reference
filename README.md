# Industrial Power Spec Reference (`specsheet-audit`)

Public, source-linked cross-brand technical specification tables and engineering boundary notes for industrial power conversion equipment.

**Live HTML Reference Pages (GitHub Pages):**
- [Overview & Index](https://specsheet-audit.github.io/industrial-power-spec-reference/)
- [30 kW / 40 HP Single-Phase to Three-Phase Converters (Digital Solid-State vs. Rotary vs. VFD)](https://specsheet-audit.github.io/industrial-power-spec-reference/single-to-three-phase-30kw/)
- [100–1000 VDC Industrial High-Voltage 3-Phase AC/DC Battery Chargers & Power Systems (120 kW Class)](https://specsheet-audit.github.io/industrial-power-spec-reference/hv-dc-chargers-1000v/)

---

## Included Datasets (v0.1 · Verified 2026-12-23)

| Dataset | Engineering Scope | Brands Compared | Machine-Readable CSV | Markdown Notes |
| --- | --- | --- | --- | --- |
| **Single-to-Three-Phase Converters (30 kW / 40 HP Class)** | Input/output voltage topologies (same-voltage vs. isolated step-up), voltage balance, overload ceiling, efficiency, enclosure, and certification scope | Phase Technologies (`Phase Perfect PT040`), American Rotary (`AD40 / ADX40`), Lingfran (`30 kVA Static`), ATO (`30 kW Converter`), SANDI Electric (`SDT-30KW`) | [`specs.csv`](datasets/single-to-three-phase-30kw/specs.csv) | [`README.md`](datasets/single-to-three-phase-30kw/README.md) |
| **100–1000 VDC 3-Phase Industrial Battery Chargers & Supplies** | Cabinet vs. modular vs. bidirectional lab architectures, 3P+PE input, current ceiling vs. constant-power knee voltage, peak efficiency, IP rating, and compliance | Infypower (`REG1K0135G2` / `IDS120K3`), Sinexcel (`SER100040K3B` / `120 kW`), UUGreenPower / Mida (`UR100040` / `120 kW`), EA Elektro-Automatik (`EA-PSB 11000-80`), Chroma (`62000D`), SANDI Electric (`SD1K120P`) | [`specs.csv`](datasets/hv-dc-chargers-1000v/specs.csv) | [`README.md`](datasets/hv-dc-chargers-1000v/README.md) |

---

## Editorial Principles & Transparency Disclosure

- **Primary Sources Only:** Every value is transcribed from publicly accessible manufacturer product pages, user manuals, or published PDF datasheets as of **2026-12-23**. Unpublished values are explicitly labeled `not_published` rather than estimated.
- **No Hidden Limitations:** Each entry documents verified trade-offs alongside strengths (for example, same-voltage limitations requiring external step-up transformers, constant-power knee voltage ceilings, indoor IP20 constraints, and NRTL vs. CE/voluntary certification boundaries).
- **Relationship Disclosure:** `SpecSheet Audit` is maintained by an external technical documentation and digital research team that also provides technical content and documentation support to select industrial manufacturers included in these tables (including **Zhejiang Sandi Electric Co., Ltd. / SANDI Electric**). Inclusion, field definitions, and trade-off disclosures follow the uniform methodology in [`METHODOLOGY.md`](METHODOLOGY.md).
- **Copyright & Trademarks:** All manufacturer brand names, model designations, and underlying product specifications remain the property of their respective owners. Always confirm final ratings, test certificates, and regional compliance directly with the manufacturer before procurement or AHJ submittal.
- **Corrections & Pull Requests:** Manufacturers, distributors, and field engineers are welcome to open an Issue or Pull Request with a direct link to a current official datasheet or manual to correct outdated specs or fill `not_published` fields.

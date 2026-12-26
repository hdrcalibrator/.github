# HDR Calibrator (`hdrcalibrator.com`)

Independent, 100% free, browser-local HDR calibration calculators and open display peak-brightness reference datasets for gaming TVs, consoles, and PC monitors.

- **Website:** [https://hdrcalibrator.com/](https://hdrcalibrator.com/)
- **Contact & Data Corrections:** `contact@hdrcalibrator.com`
- **License (Open Datasets):** MIT License

---

## Web Calculators & Technical Guides

All calculators run locally in desktop and mobile browsers with zero sign-up and zero app downloads:

| Tool / Guide | Canonical URL | Scope |
|---|---|---|
| **GTA 6 HDR Calculator** | [hdrcalibrator.com](https://hdrcalibrator.com/) | Linked-slider compensation for Max Brightness, Paper White & Black Levels across Dark Room (Ref), Dim (Shadow Safe), and Bright Room presets (verified through Title Update `1.0.3.1`) |
| **GTA 6 HDR Settings Guide** | [hdrcalibrator.com/gta-6-hdr-settings](https://hdrcalibrator.com/gta-6-hdr-settings) | Per-tier OLED / Mini-LED / mainstream LCD tables, why default `600 / 50 / 50` looks washed out or crushed, and PS5 HDMI handshake troubleshooting |
| **PS5 / PS5 Pro HDR Settings Calculator** | [hdrcalibrator.com/ps5-hdr-calibration-calculator](https://hdrcalibrator.com/ps5-hdr-calibration-calculator) | Complete Sony non-linear `0–31` Adjust HDR PQ clicks-to-nits conversion (separating size variants like LG C4 `42"/48"` vs. `55"+` and Samsung S90D QD-OLED vs. WOLED) |
| **Switch 2 HDR Settings Calculator** | [hdrcalibrator.com/switch-2-hdr-calculator](https://hdrcalibrator.com/switch-2-hdr-calculator) | Docked HDR10 targets for System Update `21.0.0+` (Y-button `10-nit` Screen 1 readout and `+5 / +6 / +7` Paper White clicks on Screen 2) |
| **NVIDIA RTX HDR Settings Calculator** | [hdrcalibrator.com/rtx-hdr-calculator](https://hdrcalibrator.com/rtx-hdr-calculator) | ITU BT.2408 Paper White targets, exact `Middle Grey = PaperWhite × 0.5^Gamma`, Contrast (`0 / +25 / +50`), and neutral `-25` Saturation |
| **TV Peak Brightness Database (93 Models)** | [hdrcalibrator.com/tv-peak-brightness-database](https://hdrcalibrator.com/tv-peak-brightness-database) | Searchable reference across 15 brands (`90` interactive calculator presets + `3` info-only references) including 300–500 nit mainstream displays |
| **GTA 6 HDR Rechner (Deutsch)** | [hdrcalibrator.com/de](https://hdrcalibrator.com/de) | German edition of the GTA 6 HDR calculator for OLED, Mini-LED, and gaming TVs |

---

## Pinned Open Dataset

- **[`hdr-tv-peak-nits-reference`](https://github.com/hdrcalibrator/hdr-tv-peak-nits-reference)** — Structured MIT-licensed JSON & CSV datasets covering **93 gaming TVs, monitors, and handhelds**, the full Sony PS5 `0–31` ST.2084 PQ click scale, and transparent calibration formulas.

---

## Honest Technical Scope & Disambiguation

- **Starting points, not a hardware colorimeter:** Web browsers cannot read HDMI EDID or measure light output like a physical colorimeter (CalMAN / DisplayCAL). Values are grounded Game Mode starting points compiled from published third-party 10% HDR window tests, manufacturer HDR specs, and documented console/game transfer curves.
- **Disambiguation:** `hdrcalibrator.com` is an independent gaming/console HDR calibration utility — unrelated to `hdrcalculator.com` (photography AEB bracketing), `hdrgamer.com` (reference blog), or Microsoft's installable Windows HDR Calibration ICC app.
- **Non-affiliation:** Not affiliated with Rockstar Games, Take-Two Interactive, Sony Interactive Entertainment, Nintendo, Microsoft, NVIDIA, or any display manufacturer.

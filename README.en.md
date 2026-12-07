<h1 align="center">Avitech LED</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> · <b>English</b>
</p>

<p align="center">
  Compact lighting / indicator LED bar with two SMD 2835 LEDs — designed in <b>KiCad</b> with all libraries bundled in the project.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/PCB-2%20layers%20%C2%B7%201.6%20mm-2E7D32" alt="2 layers, 1.6 mm">
  <img src="https://img.shields.io/badge/Size-50%20%C3%97%207.6%20mm-555555" alt="50 x 7.6 mm">
  <img src="https://img.shields.io/badge/DRC-0%20errors-brightgreen" alt="DRC passed">
  <img src="https://img.shields.io/badge/Revision-V2.0-orange" alt="V2.0">
</p>

<p align="center">
  <img src="docs/pcb-3d.png" width="95%" alt="Avitech LED – 3D render">
</p>

---

## Table of contents

- [Overview](#overview)
- [Specifications](#specifications)
- [Schematic](#schematic)
- [PCB layout](#pcb-layout)
- [Bill of materials](#bill-of-materials)
- [Wiring & power](#wiring--power)
- [Opening the project](#opening-the-project)
- [Project structure](#project-structure)

## Overview

**Avitech LED V2.0** is a slim LED bar with an SMD 2835 LED at each end — suitable as accent lighting or an indicator inside boxes, cabinets and models. Power is soldered to the **+ / −** pads in the middle, and two **M3** holes are provided for mounting.

**Highlights:**

- 💡 Two SMD 2835 LEDs — easy to fit any colour (white, warm white, red, blue…).
- 🔒 A separate current-limiting resistor per LED for even brightness at both ends.
- 🔌 Runs directly from **5 V** (USB, phone charger, microcontroller board).
- 📏 Only **50 × 7.6 mm**, with an M3 hole at each end.

## Specifications

| Parameter | Value |
|---|---|
| PCB size | 50.05 × 7.55 mm |
| Layers / thickness | 2 layers, 1.6 mm |
| LEDs | 2 × SMD 2835 (PLCC-2) |
| Current-limiting resistors | 2 × 100 Ω, 0805 |
| Recommended supply | 5 V DC (~20 mA per LED with white LEDs) |
| Power input | 2 × 2.0 × 2.0 mm solder pads (`+` / `−`) |
| Mounting | 2 × M3 holes (Ø 3.2 mm) |

## Schematic

Two **resistor + LED** branches in parallel between `+` and `GND`; each LED has its own resistor, so both draw the same current.

<p align="center">
  <img src="docs/schematic.svg" width="520" alt="Schematic">
</p>

```
TP1 (+) ──┬── R1 100Ω ──▶|── D1 ──┐
          │                       │
          └── R2 100Ω ──▶|── D2 ──┴── GND ── TP2 (−)
```

## PCB layout

<p align="center">
  <b>Top</b><br>
  <img src="docs/pcb-top.png" width="90%" alt="Top"><br><br>
  <b>Bottom</b><br>
  <img src="docs/pcb-bottom.png" width="90%" alt="Bottom">
</p>

## Bill of materials

| Ref | Qty | Part | Package | Notes |
|---|:---:|---|---|---|
| D1, D2 | 2 | SMD 2835 LED | PLCC-2 | Any colour |
| R1, R2 | 2 | 100 Ω resistor | 0805 | ≥ 1/8 W |

## Wiring & power

Solder the supply wires to the **`+`** (TP1) and **`−`** (TP2) pads.

Current per LED: **I = (V<sub>in</sub> − V<sub>f</sub>) / 100 Ω**

Example with white LEDs (V<sub>f</sub> ≈ 3.0 V):

| Supply | Current per LED | Resistor dissipation | Notes |
|:---:|:---:|:---:|---|
| 3.3 V | ≈ 3 mA | ≈ 1 mW | Dim, fine as an indicator |
| **5 V** | **≈ 20 mA** | **≈ 40 mW** | **Recommended** |
| 12 V | ≈ 90 mA | ≈ 0.8 W | ❌ Overcurrent — use a larger resistor (≈ 470 Ω) |

> [!NOTE]
> V<sub>f</sub> depends on the LED colour (red ≈ 2.0 V, white/blue ≈ 3.0 V). Recalculate the current from your LED's datasheet.

## Opening the project

Requires **KiCad 10** or newer. Symbols, footprints and 3D models are bundled in `libs/`, so the project opens without extra setup.

```bash
git clone https://github.com/Shuzukochan/Avitech-Led.git
```

Open `Avitech-Led.kicad_pro` via **File → Open Project…**.

**Export manufacturing files (Gerber + drill):**

```bash
kicad-cli pcb export gerbers -o gerber/ Avitech-Led.kicad_pcb
kicad-cli pcb export drill   -o gerber/ Avitech-Led.kicad_pcb
```

## Project structure

```text
Avitech-Led/
├── Avitech-Led.kicad_pro       # KiCad project
├── Avitech-Led.kicad_sch       # Schematic
├── Avitech-Led.kicad_pcb       # PCB layout
├── sym-lib-table               # Local symbol library table
├── fp-lib-table                # Local footprint library table
├── docs/                       # 3D renders, schematic
├── LICENSE
└── libs/
    ├── Avitech-Led.kicad_sym   # Symbols
    ├── Avitech-Led.pretty/     # Footprints: 2835 LED, 0805 R, test pad, M3 hole
    └── 3dmodels/               # 3D models (.step / .stp)
```

## License

Released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) · © 2026 Shuzukochan

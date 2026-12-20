# microMouse_GPboard

Motherboard for the USRC micromouse workshop. An **ESP32-DevKitM-1** plugs into female sockets on top; the board provides power from a **2S LiPo**, USB-C charging, two brushed-DC motor drivers and header breakouts for sensors.

## Features

| Block | Parts | Notes |
|---|---|---|
| Battery input | XT30 pigtail (J1), 5 A PTC (F1), SMBJ10A TVS (D1) | 2S LiPo, 6.0–8.4 V |
| Reverse polarity + power switch | SI4925DDY back-to-back P-FETs (MOSFET1), slide switch S1 | Switch drives the FET gates |
| USB-C charging | BQ25887 (U1), USB4105 (J2) | Standalone, 4.2 V/cell, ~1.35 A input limit. The robot is cut off while USB is plugged in (Q1/Q2). D5 lights while charging |
| Cell balancing | J5 JST-XH 3-pin (B−, mid, B+ not connected) | ~14 mA balancing (R31 = 300 Ω). Charges without a balance lead (R10/R11 fake midpoint) |
| Low-voltage cutoff | TPS3701 (U2) + Q4 | Cuts the system at ~6.0 V, restarts at ~6.9 V |
| 5 V / 3.3 V rails | 2× TPS54202 (U3, U4) | 4.95 V and 3.29 V, up to 2 A each |
| ESP32 power | SS34 (D8) into the DevKit 5 V pin | DevKit 3V3 pin not connected |
| Motor drivers | 2× DRV8876 (U5, U6) | 2–7 V motors, hardware current limit ≈ 2 A stall per motor |
| GPIO expander | TCA9534A (U8) | ToF XSHUT lines, status LED D4 |
| Level shifter | LSF0108 (U10) | 3.3 V ↔ 5 V sensor signals |
| Sensors | Analog inputs with BAT54S clamps, 5 V/3.3 V select shunts (J19–J23), I2C/SPI/UART headers, 2× JST-SH 6-pin | |
| Battery sense | 33k/10k divider → GPIO 33 | 8.4 V → 1.95 V |

## Board specification

| Item | Value |
|---|---|
| Size | 76.2 × 94.2 mm |
| Layers | 2, 1.6 mm FR-4, 1 oz |
| Min track / spacing | 0.15 mm / 0.2 mm |
| Min drill | 0.3 mm (vias 0.6/0.3 mm) |
| Assembly | Top side only, 143 parts (134 SMD + 9 through-hole) |
| Finest pitch | 0.5 mm QFN-24 (BQ25887) |
| Finish | ENIG preferred; lead-free HASL is fine (JLCPCB Economic assembly is HASL only) |

## Repository layout

```
microMouse_GPboard/
├── micromouse_pcb_v1/                KiCad 10 project (open the .kicad_pro)
│   ├── micromouse_pcb_v1.kicad_pro     Project file
│   ├── micromouse_pcb_v1.kicad_sch     Root schematic (links the 4 sheets below)
│   ├── power_management.kicad_sch      Battery input, protection, charger, cutoff, bucks
│   ├── sensor_power_rail.kicad_sch     Sensor headers, expander, level shifter
│   ├── motion.kicad_sch                Motor drivers and encoders
│   ├── MCU.kicad_sch                   ESP32-DevKitM-1 socket and GPIO breakout
│   ├── micromouse_pcb_v1.kicad_pcb     PCB layout
│   ├── micromouse_pcb_v1.kicad_dru     Custom DRC rules (documented exclusions)
│   ├── DRC.rpt                         Latest DRC report (0 errors)
│   └── fp-lib-table / sym-lib-table    Point to ../hardware (relative paths)
├── hardware/                         Project-specific symbols, footprints, 3D models
└── production/
    ├── JLCPCB/BOM_JLCPCB.csv           BOM with LCSC part numbers and JLC class
    ├── JLCPCB/CPL_JLCPCB.csv           Placement file
    ├── PCBWay/BOM_PCBWay_assembly.csv  BOM with MPNs (LCSC as alternate source)
    ├── PCBWay/CPL_PCBWay_top.csv       Placement file
    ├── BOM_self_assembly.csv           Parts you solder or plug in yourself
    └── gerbers/                        Put the exported Gerber and drill files here
```

Prices in the BOMs are estimates; the manufacturer's quote is the real number.

## Ordering

### 1. Export Gerbers and drill files

In the PCB editor press **B** (refill zones), run DRC, then **File → Fabrication Outputs → Gerbers**:

- Layers: F.Cu, B.Cu, F.Paste, F.Silkscreen, B.Silkscreen, F.Mask, B.Mask, Edge.Cuts
- Output directory: `../production/gerbers/`
- Tick *Use Protel filename extensions* and *Subtract soldermask from silkscreen*
- Click **Generate Drill Files…** → Excellon, millimetres, absolute origin, PTH and NPTH in separate files

Or from a terminal in `micromouse_pcb_v1/`:

```
kicad-cli pcb export gerbers -o ../production/gerbers/ micromouse_pcb_v1.kicad_pcb
kicad-cli pcb export drill   -o ../production/gerbers/ micromouse_pcb_v1.kicad_pcb
```

Zip the contents of `production/gerbers/` and upload that zip.

### 2a. JLCPCB

- PCB: qty 5, 2 layers, 1.6 mm, lead-free HASL
- PCB Assembly: **Economic**, top side, assembled qty 5 (minimum 2)
- Upload `production/JLCPCB/BOM_JLCPCB.csv` and `CPL_JLCPCB.csv`
- Check the placement preview, especially the rotation of U1, U3/U4, U5/U6, SOT-23 parts, diodes/LEDs, C30/C31 and J2
- If a part is out of stock, pick one with the same value and package and an equal or higher voltage rating

### 2b. PCBWay

- PCB: qty 5, 2 layers, 1.6 mm, ENIG
- Assembly: top side, qty 5
- Upload `production/PCBWay/BOM_PCBWay_assembly.csv` and `CPL_PCBWay_top.csv`
- Ask for plugged vias on the DRV8876 thermal pads, or accept slight solder wicking

## What you assemble yourself

See `production/BOM_self_assembly.csv` (quantities given for 5 boards):

- XT30 battery pigtail on J1 (**square pad = GND / −**, round pad = +)
- All female headers: 4× 1x17 (DevKit + breakout), 3× 1x8, 5× 2x5, 2× 1x6, 1× 2x6, 1× 1x4, 2× 1x2
- The ESP32-DevKitM-1 (plugs in, antenna end over the keep-out)
- Optional shunt jumpers for J19–J23

Solder the DevKit sockets with a DevKit plugged in so the two 1x17 rows stay aligned.

## Test points

Bare 1.5 mm pads (not assembled, not in the BOM), labelled on the silkscreen:

| Ref | Label | Net | Location |
|---|---|---|---|
| TP1 | GND | GND | Left of the DevKit, near U4 |
| TP2 | GND | GND | Right of the DevKit, next to TP4 |
| TP3 | VSYS | protected pwr (after switch/fuse) | Near C23, above J11 |
| TP4 | 5V | +5v | Right of the DevKit |
| TP5 | 3V3 | +3.3v | Left edge, near R29/R30 |
| TP6 | CHG | charger battery node (BQ25887 BAT) | Near R10/R22 |

Other probe points: battery voltage on the J1 XT30 pads, USB VBUS on C2, cell midpoint on J5 pin 2, low-voltage-cutoff output on R24.

## First power-up checklist

1. With no DevKit fitted, power the XT30 from a bench supply at 7.4 V with a **100 mA current limit**.
2. Switch S1 on. Measure **4.95 V** at TP4 and **3.29 V** at TP5 (against TP1/TP2).
3. Lower the supply slowly: the board should switch off at ~6.0 V and back on at ~6.9 V.
4. Plug in USB-C: the system rails must switch off.
5. Reverse the supply polarity briefly (current limited): nothing should power up.
6. Only then fit the DevKit and connect a real battery.

## Known limitations

- U8 (TCA9534) sits under the ESP32 antenna. The copper pour is removed there and the DevKit sits ~11 mm up on sockets, so the Wi-Fi/BLE impact should be minor.
- R10/R11 (fake midpoint) are 1 %: without a balance lead the pack may stop charging slightly early (~8.32 V instead of 8.4 V). This is the safe direction.
- Cell balancing is slow (~14 mA) so R31 stays within its 0603 power rating.
- One cosmetic DRC warning remains (C4 label 0.003 mm from the L1 outline).

## Status

Rev 1: DRC clean, ready to order. Rev 2 (4-layer) will be developed on a separate branch.

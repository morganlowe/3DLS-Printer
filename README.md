# 3DLS 3D Printer

The **3DLS** (3D Lion S) is a custom open-hardware 3D printer from Morninglion Industries, built around a rigid 2020/2040 aluminum extrusion frame.

![3DLS Rail Edition](Rails/RailDLS.png)

---

## Current Active Machine Configuration

> [!IMPORTANT]
> **Active Build Specifications (MGN12 + K1 Direct Drive + Bondtech BMG):**
> - **Motion System:** Dual-axis **MGN12 linear rails** on both **X and Y axes** (replaces legacy leadscrews/rods).
> - **Toolhead Extruder:** **Bondtech BMG** direct-drive extruder.
> - **Hotend:** **Creality K1 / K1C Ceramic Hotend** with quick-swap high-flow nozzle assembly.
> - **Part Cooling:** High-static-pressure **7530 blower fan** with the **Lion Fan Duct THICC V2**.
> - **Hotend Cooling:** 4010 axial fan (Noctua NF-A4x10 or standard 4010).
> - **Bed Leveling:** BLTouch / 3D Touch auto-bed leveling sensor mount integrated.
> - **Bed Mounting:** Ender-3 format heated bed on MGN12C carriage blocks via THICC bed adapters.

<p align="center">
  <img src="Rails/Toolhead_K1_BMG/k1%201.png" width="48%" alt="K1 Direct Drive Toolhead Isometric" />
  <img src="Rails/Toolhead_K1_BMG/k1%202.png" width="48%" alt="K1 Direct Drive Toolhead Exploded View" />
</p>

---

## Current Build Print Checklist (BOM)

Print all parts below to build the current active revision of the printer.

> [!TIP]
> **Print Material Recommendations:**
> - **Toolhead parts (`Toolhead_K1_BMG`):** Print in **ABS, ASA, or PETG** for thermal resistance near the K1 hotend and heated bed. 4 walls / 40%+ infill recommended.
> - **Axis brackets & rail adapters (`X` & `Y`):** Print in **PETG, ABS, or PLA+** with 4–5 perimeters for mechanical stiffness.

### 1. Toolhead (Creality K1 + Bondtech Direct Drive)
Located in [`Rails/Toolhead_K1_BMG/`](Rails/Toolhead_K1_BMG/):

| Part | File Link | Qty | Material | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Lion K1 Mount Base** | [Lion K1 Mount base.STL](Rails/Toolhead_K1_BMG/Lion%20K1%20Mount%20base.STL) | 1 | ABS / ASA / PETG | Primary carriage plate mounting BMG extruder, K1 hotend, and BLTouch |
| **Lion Fan Duct THICC V2** | [Lion Fan Duct THICC V2.STL](Rails/Toolhead_K1_BMG/Lion%20Fan%20Duct%20THICC%20V2.STL) | 1 | ABS / ASA / PETG | Dual-outlet high flow part cooling duct (V2.1 also available) |
| **7530 Blower Fan Holder** | [75fan holder.STL](Rails/Toolhead_K1_BMG/75fan%20holder.STL) | 1 | ABS / ASA / PETG | Secure bracket for the 7530 centrifugal blower fan |
| **BMG Plug / Spacer** | [BMG plug.STL](Rails/Toolhead_K1_BMG/BMG%20plug.STL) | 1 | PETG / ABS | Filament path alignment spacer for Bondtech BMG |

### 2. X-Axis (MGN12 Linear Rail Conversion)
Located in [`Rails/X axis rails/`](Rails/X%20axis%20rails/):

| Part | File Link | Qty | Notes |
| :--- | :--- | :---: | :--- |
| **X Rail Carriage** | [X axis rail - Rail Carriage-1.STL](Rails/X%20axis%20rails/X%20axis%20rail%20-%20Rail%20Carriage-1.STL) | 1 | Interfaces the MGN12 carriage block to the toolhead mount |
| **X Motor Mount** | [X axis rail - X rail motor side-1.STL](Rails/X%20axis%20rails/X%20axis%20rail%20-%20X%20rail%20motor%20side-1.STL) | 1 | NEMA 17 motor mount on the drive side |
| **X Idler / Off Side** | [X axis rail - X Rail Mount Off Side-1.STL](Rails/X%20axis%20rails/X%20axis%20rail%20-%20X%20Rail%20Mount%20Off%20Side-1.STL) | 1 | Belt tensioner & idler bearing side |
| **Bearing Cap** | [X axis rail - Bearing Cap^X axis rail-1.STL](Rails/X%20axis%20rails/X%20axis%20rail%20-%20Bearing%20Cap%5EX%20axis%20rail-1.STL) | 2 | Secures 608RS / 688 idler bearings |

### 3. Y-Axis (MGN12 Linear Rail Conversion)
Located in [`Rails/Y axis MGN12C rails/`](Rails/Y%20axis%20MGN12C%20rails/):

| Part | File Link | Qty | Notes |
| :--- | :--- | :---: | :--- |
| **Rail to Bed Adapter (THICC)** | [Rail to Bed Adapter THICC.STL](Rails/Y%20axis%20MGN12C%20rails/Rail%20to%20Bed%20Adapter%20THICC.STL) | 4 | Heavy-duty mounts connecting heated bed plate to MGN12C blocks |
| **Y Rail Mount (Rear/Main)** | [Rail Mount.STL](Rails/Y%20axis%20MGN12C%20rails/Rail%20Mount.STL) | 2 | Secures MGN12 rails to the 2020/2040 Y frame extrusions |
| **Y Rail Mount (Front)** | [Rail Mount Front.STL](Rails/Y%20axis%20MGN12C%20rails/Rail%20Mount%20Front.STL) | 2 | Front rail locating brackets |
| **Y Endstop Mount V2** | [Endstop mount V2.STL](Rails/Y%20axis%20MGN12C%20rails/Endstop%20mount%20V2.STL) | 1 | Adjustable mechanical microswitch trigger mount |

### 4. Frame Upgrades & Accessories
Located in [`Improved Parts/`](Improved%20Parts/) and [`STLs/`](STLs/):

| Part | File Link | Qty | Notes |
| :--- | :--- | :---: | :--- |
| **Z Anti-Rattle Top** | [Z top Anti-rattle.STL](Improved%20Parts/Z%20top%20Anti-rattle.STL) | 2 | Stabilizes top of lead screws to eliminate vibration |
| **New Z Motor Mounts** | [New Z Motor Mount.STL](Improved%20Parts/New%20Z%20Motor%20Mount.STL) | 2 | Stiffened bottom motor mounts for dual Z leadscrews |
| **Lion Wire Channels** | [Lion Wire Channel STLs](STLs/) | As needed | Snap-on 2020 extrusion wire routing channels & elbow covers |

### 5. Original Print Kit (Thingiverse Release)
Located in [`STLs/3DLS Kit/`](STLs/3DLS%20Kit/). Print according to your chosen options:

| Folder | Notes |
| :--- | :--- |
| `12864 LCD Case` | Enclosure and knob for the 12864 LCD controller |
| `Accessories` | MOSFET mounts, Bowden inlets, spool holder, adapters |
| `BLTouch Spacers` | Probe spacers in 0.5 mm steps (1 mm – 4 mm) |
| `Bondtek E3D Direct Drive Extruder` | Direct drive extruder mount, fan duct, chain adapter |
| `Chimera Dual Mount` | Dual extruder (Chimera) carriage, fan shroud and photos |
| `Closed Loop Control Parts` | Closed loop magnet/encoder mounts |
| `CR-10 Extruder Mount` | CR-10 style extruder mount and fan shroud |
| `Dual MK8 Hotend Mount Use Ender3 Hotend` | Dual MK8 hotend mount for Ender-3 hotends |
| `Frame Parts` | Frame brackets and braces |
| `Lion Mount Front Sensor Single` | Single front sensor mount and photos |
| `Lion Mount Not Bowden` | Direct drive Lion mount (non-Bowden) |
| `Raspberry Pi Parts` | Raspberry Pi case and 2020 rail mount |
| `SKR Board Parts` | SKR board mounts |
| `Wire Management` | Wire channels, terminal block, cord grips, wire loop |
| `X Axis Parts` | X axis brackets and mounts |
| `Y axis Parts` | Y axis brackets and mounts |
| `Z Axis Parts` | Z axis brackets and mounts |

---

## Repository Directory Guide

```text
.
├── Rails/                          <-- CURRENT ACTIVE BUILD SYSTEM
│   ├── Toolhead_K1_BMG/            <-- Creality K1 hotend + Bondtech BMG direct drive (STLs, CAD, STEP)
│   ├── X axis rails/               <-- MGN12 X carriage, motor mounts, bearing caps
│   ├── Y axis MGN12C rails/        <-- MGN12 Y rail mounts, bed adapters, endstop bracket
│   ├── Z rails/                    <-- Z rail brackets and tops
│   ├── 3DLS.SLDASM                 <-- Full printer assembly with linear rails
│   └── Rail Carriage.SLDPRT        <-- Master X rail carriage CAD
│
├── Improved Parts/                 <-- Iterated components (Anti-rattle Z tops, HD motor mounts)
├── CAD_Files/                      <-- Original SolidWorks (.SLDPRT, .SLDASM, .STEP) baseline CAD
├── STLs/                           <-- Baseline & modular accessory printables (wire management, LCD, cases)
│   ├── 3DLS Kit/                   <-- Original print kit, sorted by printer section/option
│   └── Logos/                      <-- Printable Lion Desk logo
├── Firmware/                       <-- Marlin firmware source (2.0.5.3 and 2.0.7.2 3DLS)
├── Instructions/                   <-- Build manual (PDF + ODT), alignment guide, plug key spreadsheet
├── GCode/                          <-- Test print G-code (3DBenchy)
├── Gallery/                        <-- Build photos and speed test screenshots
├── Images/                         <-- High-resolution renders, assembly photos, diagrams, logos
│
├── X Axis Screw/                   <-- [LEGACY] Original leadscrew-driven X axis
├── Y axis Screw/                   <-- [LEGACY] Original leadscrew-driven Y axis
└── Archives/                       <-- Compressed archives of earlier iterations
```

---

## Firmware

Two Marlin configurations are included:

- [`Firmware/Marlin-2.0.5.3/`](Firmware/Marlin-2.0.5.3/) – Marlin 2.0.5.3 source for the 3DLS.
- [`Firmware/Marlin-2.0.7.2 3DLS/`](Firmware/Marlin-2.0.7.2%203DLS/) – Marlin 2.0.7.2 source configured for the 3DLS.

A pre-built binary for the LPC1769 board is at `Firmware/Marlin-2.0.7.2 3DLS/.pio/build/LPC1769/firmware.bin`.

---

## Hardware References & COTS Components

- **Linear Rails:** MGN12 linear rails with MGN12C / MGN12H carriages
- **Extruder:** Bondtech BMG (or quality 3:1 dual-drive clone)
- **Hotend:** Creality K1 / K1C Ceramic Hotend
- **Part Cooling Fan:** 7530 Centrifugal Blower (e.g. Same Sky CBM-7530CF-120-282 / 24V equivalent)
- **Heatsink Fan:** 4010 Axial (Noctua NF-A4x10 or standard 24V 4010)
- **Probe:** BLTouch / 3D Touch V3.1
- **Bed:** Standard 235x235mm (Ender-3 profile) heated bed

---

## Credits & License

Original 3DLS design and release by **Morninglion Industries** (morganlowe) on Thingiverse: <https://www.thingiverse.com/thing:4031698>.

Licensed under Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0). See [LICENSE](LICENSE).

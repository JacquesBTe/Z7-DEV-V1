# Z7-DEV-V1

A 10-layer Xilinx Zynq-7000 SoC development board built in Altium Designer, with DDR3L memory, Gigabit Ethernet, USB-C OTG, eMMC and QSPI boot flash, and a dual mezzanine expansion interface.

Designed as a from-scratch exercise in high-speed mixed-signal PCB design: controlled-impedance routing, length- and skew-matched DDR3L, split ground architecture, and a manufacturing package verified against fab capability before ordering.

> **Status:** Rev 1 complete and to be submitted for fabrication. Bring-up pending.

---

## Specifications

| | |
|---|---|
| **SoC** | Xilinx Zynq-7000 `XC7Z010-2CLG400I` — dual-core ARM Cortex-A9 PS + Artix-7 PL |
| **Memory** | DDR3L, 16-bit interface |
| **Storage** | Samsung `KLMBG2JETD-B041` eMMC · Winbond `W25Q128JV` 128 Mbit QSPI flash |
| **Connectivity** | Gigabit Ethernet (RJ45) · USB 2.0 High-Speed OTG over USB-C · USB-C debug/UART |
| **Expansion** | Dual mezzanine connectors — PS MIO + PL Bank 35 (single-ended), PL Bank 34 (differential pairs) |
| **Board** | 90 × 60 mm, 10 layers, 1.6 mm, FR4 TG170, ENIG |
| **Tool** | Altium Designer |

---

## Layer stack

Ten layers at 1.6 mm, 1 oz outer / 0.5 oz inner, built on JLCPCB's `JLC10161H-1080` stackup.

| Layer | Function | Notes |
|---|---|---|
| L1 | Signal | Component side, microstrip |
| L2 | GND | Reference for L1 |
| L3 | Power | Plane |
| L4 | Signal | Mixed reference (L3/L5) — low-speed routing only |
| L5 | GND | |
| L6 | Signal | Stripline, GND-referenced both sides |
| L7 | GND | |
| L8 | Signal | Stripline, GND-referenced both sides |
| L9 | GND | |
| L10 | Signal | Bottom side, microstrip |

Six of ten layers are ground or power, giving every high-speed layer a solid adjacent reference. L6 and L8 sit between ground planes and carry the critical routing; L4 is deliberately restricted to slow signals because it references a power plane on one side.

---

## Signal integrity

**Controlled impedance** — 50 Ω single-ended and 100 Ω differential, specified to JLCPCB at ±10% with a TDR test report. Targets chosen over UG933's 40/80 Ω recommendation for DDR3L after evaluating the trade-off against routing density on a 90 × 60 mm board.

**DDR3L** — length and skew matched using Altium xSignals, with DQ/DM to DQS and address/control to CK held within the ±10 ps budget from UG933 Table 5-9. CK routed equal to or longer than DQS per byte lane. VTT termination from a dedicated regulator, with VTT and VREF kept on separate nets.

**Ground architecture** — chassis ground (CGND) is a separate island from signal ground, tied at a single controlled point through a 1 nF capacitor and a DNP resistor footprint. A perimeter via fence at 2.00 mm pitch surrounds the board; aperture spacing is sized to stay effective through the low-GHz range.

**Via-in-pad** — 0.15 mm drill / 0.3 mm pad, epoxy filled and capped (IPC-4761 Type VII) for BGA escape routing under the CLG400 package.

**Timing verification** — QSPI and eMMC/SDIO interfaces checked against DS187 switching characteristics and vendor skew budgets rather than assumed.

---

## Deviations from the reference

This board follows the architecture of the **ZettBrett Reloaded** reference design from Phil's Lab / Fedevel's *Advanced Digital Hardware Design* course, with deliberate changes:

- **USB-C on both ports** in place of micro-USB. This required adding CC detection logic the original didn't need — a `TUSB320LAI` provides dual-role port detection and drives the ULPI PHY's OTG ID input, replacing the simple ID pin strap that a micro-USB OTG receptacle gives you for free.
- Component selection and placement reworked around the revised connector set and board outline. Some old components like barrel jack power protection IC was updated to a modern and available part then redesigned accordingly. 

---

## Manufacturing (To be Sent)

Fabricated and assembled at JLCPCB.

| | |
|---|---|
| Stackup | `JLC10161H-1080`, layer sequence specified |
| Copper | 1 oz outer / 0.5 oz inner |
| Impedance | Controlled, ±10%, TDR test report |
| Min via | 0.15 mm drill / 0.3 mm pad |
| Via covering | Epoxy filled & capped (POFV) |
| Surface finish | ENIG, 1 µ" gold |
| Soldermask | Blue, white silkscreen |
| Assembly | Both sides, SAC305 lead-free |

Gerbers, drill files, assembly drawings, BOM and pick-and-place are in `Project Outputs for Z7-DEV-V1/`.

---

## Repository layout

```
├── *.SchDoc                        Schematic sheets
├── Z7-DEV-V1.PcbDoc                PCB layout
├── Z7-DEV-V1.PrjPcb                Altium project
├── Documentation/                  Rendered schematic, copper layers, 3D views (PDF)
├── Project Outputs for Z7-DEV-V1/  Gerbers, drill, BOM, pick-and-place
├── Datasheets/                     Vendor documentation for the parts used
└── miscellaneous/                  Package delay data, working notes
```

Altium's `History/`, `__Previews/` and ECO log folders are excluded — they're regenerated locally and aren't part of the design.

---

## Schematic sheets

| Sheet | Contents |
|---|---|
| Overview | Top-level block diagram |
| Power | Input protection, eFuse, buck regulators, rail sequencing |
| Zynq Processing System (PS) | PS banks, MIO assignment, boot mode |
| Zynq Programmable Logic (PL) | PL banks 34/35 |
| Zynq Power and Decoupling | Per-bank decoupling network |
| Zynq DDR Interface & Termination | DDR bank, VTT/VREF generation |
| 1GB DDR3L Modules | DDR3L devices and routing constraints |
| Gigabit Ethernet | PHY, magnetics, RJ45 |
| USB2.0 High-Speed (OTG) | ULPI PHY, USB-C receptacle, CC logic, ESD |
| Zynq Config, JTAG, Debug | QSPI boot flash, eMMC, JTAG, UART |
| Mezzanine Connectors | Expansion headers |

---

## Credits

Architecture based on the **ZettBrett Reloaded** reference design by [Phil's Lab](https://www.phils-lab.net/) as taught in the Fedevel *Advanced Digital Hardware Design* course. Layout, component changes and the USB-C redesign are my own work.

## Author

**Jacques Te** — [GitHub](https://github.com/JacquesBTe) · [LinkedIn](https://linkedin.com/in/jacques-te/) · [Portfolio](https://jacquesbte.github.io)

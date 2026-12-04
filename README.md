# Boost DC-DC 100V–150V (300W, 2A)

![Status](https://img.shields.io/badge/Status-Rev%201.0%20%7C%20Designed%20(Not%20Fabricated)-orange)
![CAD](https://img.shields.io/badge/CAD-Altium%20Designer-blue)
![Power](https://img.shields.io/badge/Output-150V%20%40%202A%20(300W)-success)
![Frequency](https://img.shields.io/badge/Switching%20Freq-100%20kHz-informational)

A complete schematic and 2-layer PCB design for a **300W non-isolated DC-DC Boost Converter** ($100\text{ V DC}$ input to $150\text{ V DC}$ output at $2\text{ A}$), designed in **Altium Designer**. The architecture is built around the `TL494BD` PWM controller, `ICL7667EBA` high-speed MOSFET gate driver, and `NCP781BMN150TAG` high-voltage auxiliary linear regulator.

> **Project Status (Rev 1.0):** This hardware revision is **designed and DRC-verified (0 electrical violations)**, but has **not yet been fabricated or bench-tested**. A full post-design engineering audit—including known limitations and concrete corrective actions for **Rev 2.0**—is documented below and in the [Technical Design Report (PDF)](./Technical%20Design%20Report%20-%20100V%20to%20150V%20Boost%20Converter.pdf).

---

## Key Specifications

| Parameter | Symbol | Target Value |
| :--- | :---: | :--- |
| **Input Voltage** | $V_{in}$ | $100\text{ V DC}$ |
| **Output Voltage** | $V_{out}$ | $150\text{ V DC}$ |
| **Rated Output Current** | $I_{out}$ | $2.0\text{ A}$ |
| **Rated Output Power** | $P_{out}$ | $300\text{ W}$ |
| **Switching Frequency** | $f_{sw}$ | $100\text{ kHz}$ |
| **Output Voltage Ripple** | $\Delta V_{out}$ | $\le 0.5\%$ ($\le 0.75\text{ V}$) |
| **Auxiliary Control Rail** | $V_{aux}$ | $15\text{ V DC}$ |
| **PCB Dimensions** | — | $135.25\text{ mm} \times 67.82\text{ mm}$ (2-Layer FR-4) |

---

## Circuit Architecture

* **Input & Output Protection:** Input/output fuses (`F1 = 5A`, `F2 = 3A`) and Metal Oxide Varistors (`VR1 = 14D151K`, `VR2 = 14D221K`) for over-current and surge clamping.
* **Boost Power Stage:** $0.6\text{ mH}$ main inductor (`L1`), `TO-247` power MOSFET (`Q1`), ultrafast recovery diode `MUR460` (`D4`), and two parallel $10\text{ }\mu\text{F}$ output film capacitors (`C12`, `C13`, $20\text{ }\mu\text{F}$ total).
* **Snubber Network:** Turn-on/turn-off snubber comprising `Ls` (`RLS-397-R`), `D5` (`MUR460`), `D3` (Schottky, `TO-220AC`), `Cs` ($430\text{ pF}$), and $2\text{ W}$ resistors `R1` and `R2` ($1\text{ k}\Omega$).
* **Auxiliary $15\text{ V}$ Supply:** `NCP781BMN150TAG` (`U1`) high-voltage LDO deriving $15\text{ V}$ directly from the $100\text{ V}$ input bus.
* **Control & Gate Drive:** `TL494BD` (`U2`) with $2.2\text{ k}\Omega$ open-collector pull-up (`R13`), voltage feedback divider (`R5 = 145kΩ`, `R6 = 5kΩ`), and `ICL7667EBA` (`U3`) gate driver with $5\text{ }\Omega$ gate resistor (`R12`) and `1N5818G` fast turn-off diode (`Dg`).

---

## Schematic & PCB Previews

### Complete Schematic
![Complete Schematic](Images/5.png)

### 3D PCB Renders

| Top 3D View | Isometric 3D View |
| :---: | :---: |
| ![Top 3D View](Images/1.png) | ![Isometric 3D View](Images/4.png) |

| Control Section Close-Up | Bottom Layer View |
| :---: | :---: |
| ![Control Section Close-Up](Images/2.png) | ![Bottom Layer View](Images/3.png) |

---

## PCB Layout Highlights

* **Functional Partitioning:** High-voltage power paths are strictly separated from the low-voltage SMD control section (`U1`, `U2`, `U3`) in the bottom-left corner.
* **Trace Sizing:** Main power and power-ground traces are routed at **$3.0\text{ mm}$**, gate/snubber paths at **$0.8\text{ mm}$–$1.0\text{ mm}$**, and control signals at **$0.3\text{ mm}$–$0.5\text{ mm}$**.
* **Star Grounding:** Control ground is routed locally and tied to the power ground at a single point near the source of `Q1`.
* **Thermal Layout:** `Q1` (`TO-247`) and `D3` (`TO-220AC`) are aligned along the bottom edge for shared heatsink mounting (requires electrically insulating silicone pad).

---

## Known Issues & Rev 2.0 Roadmap

A post-design engineering audit identified the following items that should be addressed **before physical fabrication** (detailed calculations and root-cause analysis are provided in the [Technical Design Report (PDF)](./Technical%20Design%20Report%20-%20100V%20to%20150V%20Boost%20Converter.pdf)):

### Critical (Must Fix Before Fabrication)
1. **DC Fuse Breaking Capacity:** Replace standard $5\times20\text{ mm}$ glass AC fuses with sand-filled ceramic fuses explicitly rated for $\ge 250\text{ V DC}$; make `F1` Time-Lag (slow-blow).
2. **Startup Inrush Current ($\approx 18.25\text{ A}$):** Add a $10\text{ }\Omega$–$20\text{ }\Omega$ NTC thermistor or pre-charge circuit at the input to prevent `F1` tripping and `L1` saturation when charging `C12/C13`.
3. **Auxiliary LDO (`U1`) Thermal Overload:** Dropping $100\text{ V} \rightarrow 15\text{ V}$ at $\sim 20\text{ mA}$ dissipates $\sim 1.7\text{ W}$ in a `6-DFN` package. Remove the `R3/R4` divider (tie `ADJ/SEN` directly to `OUT`) and replace `U1` with a high-voltage buck converter IC (e.g., `LM5017`/`LM5164`).

### High & Medium Priority Improvements
* **Input Bulk Capacitance:** Add a $47\text{ }\mu\text{F}$–$100\text{ }\mu\text{F}$ ($\ge 200\text{ V}$) bulk capacitor + $0.1\text{ }\mu\text{F}$ ($250\text{ V}$) ceramic capacitor near `L1`.
* **Boost Diode (`D4`) Thermal Upgrade:** Upgrade axial `MUR460` ($\sim 2.5\text{ W}$ loss) to a `TO-220AC` SiC Schottky diode mounted on the heatsink.
* **Soft-Start & Loop Compensation:** Increase `C10` from $100\text{ pF}$ ($100\text{ }\mu\text{s}$) to $1\text{ }\mu\text{F}$–$4.7\text{ }\mu\text{F}$ for ms-range soft-start; verify Type-II/III compensation in PSpice against the $8.84\text{ kHz}$ RHPZ ($f_c \le 1.7\text{ kHz}$).
* **Component Ratings & Setpoint Trim:** Specify exact part numbers and voltage margins ($\ge 250\text{ V}$ for `Q1`, `C12`, `C13`; $\ge 200\text{ V}$ for `C5`, `C6`; $I_{sat} \ge 4.5\text{ A}$ for `L1`) and add a trimmer with standard $4.99\text{ k}\Omega$ (1%) in the `R6` feedback branch.
* **PCB Mechanical & HV Rules:** Enforce an IPC-2221 `HighVoltage` clearance rule ($\ge 1.5\text{ mm}$–$2.0\text{ mm}$), shorten the `U3`–`Q1` gate loop ($< 10\text{ mm}$), add a $10\text{ k}\Omega$ gate-source pull-down resistor, and add M3 mounting holes + test points.

---

## Repository Structure

```text
├── Boost DC-DC_100~150V_300W_2A.PrjPcb               # Altium Designer Project File
├── Sheet1.SchDoc                                     # Complete Schematic Document
├── PCB2.PcbDoc                                       # 2-Layer PCB Layout Document
├── lib/                                              # Custom Schematic & PCB Libraries
├── Images/                                           # Schematic & 3D PCB Renders (1.png – 5.png)
├── Technical Design Report - 100V to 150V Boost Converter.pdf  # Full Technical Report & Audit
├── .gitignore                                        # Altium Designer Git Ignore Rules
└── README.md                                         # Project Overview
```

---

## Documentation

For complete mathematical derivations, full system power-loss budget, heatsink thermal resistance calculations, BOM audit, and the PSpice/bench verification plan, please see:
* **[Technical Design Report - 100V to 150V Boost Converter (PDF)](./Technical%20Design%20Report%20-%20100V%20to%20150V%20Boost%20Converter.pdf)**
<div align="center">

# ⚡ Variable DC Power Supply

**A dual-channel adjustable bench supply with fault monitoring, designed in KiCad, simulated in Proteus and built on a milled PCB**

![KiCad](https://img.shields.io/badge/KiCad-8.0-314CB0?logo=kicad&logoColor=white)
![Proteus](https://img.shields.io/badge/Simulation-Proteus-1C79B3)
![Status](https://img.shields.io/badge/PCB-needs%20rework-orange)
![Course](https://img.shields.io/badge/KUET-ECE%202200-006a4e)

<img src="docs/images/pcb-milled.jpg" width="720" alt="Milled PCB held against the light">

</div>

> [!IMPORTANT]
> **Project status:** the design was simulated and tested on a breadboard. The assembled PCB short-circuited after soldering and did not work properly; the board had no solder mask. The KiCad design also has wiring errors in the monitoring stage. Read [Known issues](#-known-issues) before building it.

## 📑 Contents

[Overview](#-overview) · [Architecture](#-architecture) · [How it works](#-how-it-works) · [Design files](#-design-files) · [Results](#-results) · [Fabrication](#-fabrication) · [Cost](#-cost) · [Challenges](#-challenges) · [Known issues](#-known-issues) · [Author](#-author)

## 🔍 Overview

A DC power supply provides the steady voltage that electronic circuits run on. A *variable* supply lets you set that voltage to suit the circuit under test, which makes it a basic tool for design and debugging. This project takes stepped-down AC, rectifies and smooths it, and feeds two adjustable regulator channels, with monitoring and protection stages around them.

**Objectives**

- Convert AC mains into stable, adjustable DC.
- Allow both voltage and current to be adjusted.
- Protect connected circuits against over-voltage, under-voltage and short circuits.
- Take the design from simulation to breadboard to PCB.

**Intended features:** positive and negative regulated outputs, over- and under-voltage protection, short-circuit protection and current adjustment. See [Known issues](#-known-issues) for where the current design falls short of these.

| Block | Implementation (KiCad) |
|---|---|
| Rectifier and filter | 1N5408 bridge, 2200 µF capacitor |
| Auxiliary rail | LM7812 |
| Adjustable regulation | 2 × LM317T, voltage set by potentiometer |
| Current adjustment | 2 × 2SC5200 pass transistors with potentiometers |
| Voltage monitoring | 2 × LM741 comparators, zener references, LEDs |
| Disconnect | Relay driven by BD135 transistors |
| Short-circuit stage | BD135 + TIP42C on each channel, LED indicator |

## 🧩 Architecture

```mermaid
flowchart LR
    AC[Mains] --> T[Step-down<br/>transformer] --> BR[Bridge rectifier<br/>+ 2200 µF]
    BR --> RL{Relay}
    BR --> AUX[LM7812<br/>auxiliary rail]
    AUX --> MON[LM741 voltage<br/>monitors]
    MON -- fault --> RL
    RL --> A[LM317T<br/>channel A] --> CA[Current<br/>adjust] --> SA[Short-circuit<br/>stage] --> OA((Output J4))
    RL --> B[LM317T<br/>channel B] --> CB[Current<br/>adjust] --> SB[Short-circuit<br/>stage] --> OB((Output J5))
```

## ⚙️ How it works

Figures in this section are from the Proteus simulation, an earlier iteration that uses some different parts from the KiCad design (for example 2N3055, 2N2222 and 2N2905 transistors).

### 1. Rectification and filtering

A transformer steps the mains down, and a four-diode bridge converts the AC into pulsating DC. The 2200 µF capacitor charges near each peak and supplies the load between peaks, which reduces ripple. An LM7812 derives an auxiliary rail from this DC.

![Rectification](docs/images/sim-rectification.png)

### 2. Voltage adjustment

Each channel uses an LM317T, which holds about 1.25 V between its output and adjust pins. A potentiometer changes the resistance below the adjust pin, and so the output:

```text
Vout ≈ 1.25 V × (1 + R2 / R1)
```

With the simulation values (R1 = 620 Ω, R2 = 0 to 10 kΩ), this gives about 1.25 V to 21 V, provided the input is high enough. A diode and capacitors around the regulator help with protection and noise.

### 3. Current adjustment

A power transistor (2SC5200 in KiCad) sits across the path from the regulator to the output stage. Its potentiometer changes the base bias, and so how much current the transistor passes. This is a manual adjustment, not a precise constant-current limit.

![Regulation](docs/images/sim-regulation.png)

### 4. Over- and under-voltage monitoring

Two LM741 op-amps are intended to work as comparators (the KiCad wiring currently has errors, listed under [Known issues](#-known-issues)). Each compares a resistor-divider sample of the supply with a fixed zener reference (1N4735A, 6.2 V). When the sample crosses the threshold, the comparator output goes high, switches on a transistor and lights an LED. In the KiCad design, these transistors also drive the relay that is meant to disconnect both regulator channels.

![Monitor A](docs/images/sim-voltage-monitor-a.png)
![Monitor B](docs/images/sim-voltage-monitor-b.png)

### 5. Short-circuit protection

Each channel has a PNP series switch (TIP42C) held on by an NPN transistor (BD135), which takes its base drive from the output itself.

1. **Normal operation:** output voltage is present, the BD135 conducts and keeps the TIP42C on.
2. **Short circuit:** output voltage collapses, the BD135 turns off and so does the TIP42C.
3. **Indication:** the LED and resistor across the TIP42C light up and pass only a small current.

Recovery depends on the output rising again after the short is removed, so a heavy load may keep the stage switched off.

![Short circuit](docs/images/sim-short-circuit.png)

## 🛠 Design files

### Schematic
![KiCad schematic](docs/images/schematic.jpg)

### PCB layout
![KiCad PCB layout](docs/images/pcb-layout.jpg)

The board was designed in KiCad and milled using the exported Gerber files. The photo at the top shows the copper side, so it appears mirrored relative to this view.

## 📊 Results

Measured on the simulation and breadboard. No PCB measurements were recorded. Efficiency is output power divided by input power; most of the loss in a linear supply like this becomes heat.

| Parameter | Proteus | Breadboard |
|---|---|---|
| Output voltage range | -20 to 0 V, 0 to 20 V | -20 to 0 V, 0 to 20 V |
| Input voltage | 25 V | 26 V |
| Input current | 2.22 A | 2.15 A |
| Output current | 0.667 A | 0.4 A |
| Load resistance | 30 Ω | 50 Ω |
| Input power | 55.5 W | 56 W |
| Output power | 2 × 13.33 W | 2 × 8 W |
| Efficiency | 48 % | 28.6 % |

## 🏭 Fabrication

1. Open `hardware/kicad/PS 04.kicad_pro` in KiCad 8.
2. `hardware/gerbers/` holds the single-layer set used for this revision: front copper, board outline, drill and job files. Fix the errors below and export again before making a new board.
3. Mill or order the board.
4. Before soldering, check for copper bridges with a multimeter in continuity mode.
5. Fit heatsinks to the regulators and power transistors, keeping tabs electrically isolated.
6. First power-up: use a current-limited source or a series lamp, and check each rail before connecting a load.

> [!WARNING]
> The transformer primary is at mains voltage. Use a fuse, insulate all mains terminals and use an enclosure.

## 💰 Cost

The proposal estimated 800 BDT. The final spend was **1254 BDT**, as efforts to improve performance and precision added cost. The list is also in [`hardware/bom/bom.csv`](hardware/bom/bom.csv). It records purchases and does not match the KiCad schematic part for part.

| Item | Qty | Cost (BDT) | Item | Qty | Cost (BDT) |
|---|---|---|---|---|---|
| Transformer | 1 | 295 | 7812 IC | 2 | 20 |
| Diode | 5 | 10 | LM317T IC | 1 | 20 |
| Capacitor | 5 | 53 | NPN transistor | 3 | 12 |
| Resistor | 20 | 20 | PNP transistor | 1 | 30 |
| Potentiometer | 4 | 60 | Power transistor | 2 | 150 |
| Relay | 1 | 35 | Zener diode | 2 | 4 |
| LM741 IC | 2 | 30 | LED | 4 | 5 |
| 7809 IC | 1 | 10 | Junction | 2 | 80 |
| PCB board | 1 | 300 | Breadboard | 1 | 120 |

AC source and multimeter were not costed.

## 🧗 Challenges

- **Component selection:** finding parts that met the voltage, current and protection requirements.
- **Voltage regulation:** keeping the output stable as the load changed.
- **Current regulation:** holding current steady through load changes.
- **Short-circuit protection:** responding quickly without tripping unnecessarily.
- **Monitor thresholds:** avoiding false trips, especially from voltage spikes.
- **PCB layout and assembly:** limiting noise and interference, and soldering without solder mask.
- **Testing:** confirming that protection acts under faults without disturbing normal operation.

**Why it is a complex engineering problem:** rectification, regulation, switching and protection each have their own constraints, and they must work together. Ripple, stability, heat dissipation, interference, layout and cost all trade off against one another.

## 🐞 Known issues

These come from testing and from a visual review of the schematics. Check them against the source files.

- **Op-amp pins (critical):** on both LM741s, output pin 6 is tied to the 12 V rail, the base resistor is driven from power pin 7, and ground pin 4 is unconnected. Pin 7 should go to 12 V, pin 6 to the base resistor and pin 4 to ground.
- **Relay contacts (check):** pin 4 goes to ground and pin 3 to the supply rail. If pin 4 is the normally closed contact, the regulators get power only while the coil is energised, the reverse of the intended protection. Confirm with the relay datasheet.
- **Indicators:** LD271 is an infrared LED, so use visible LEDs. Check the current too, as D6 and D10 sit in series with the relay coil path.
- **Zener values:** D1 and D7 are still `1N47xxA`.
- **Output connectors:** the return pin of J4 and J5 connects only to headers J6 and J7, so it needs the external link or meter fitted there.
- **PCB shorts:** add solder mask and increase copper clearance in the next revision.
- **Negative output:** the KiCad schematic uses two LM317T channels sharing one positive input and ground, so both outputs would be positive. A true negative rail needs a suitable supply (such as a centre-tapped transformer) and a negative regulator (such as LM337).
- **Minimum voltage:** an LM317 in this configuration bottoms out near 1.25 V, not 0 V.
- **Monitor thresholds:** with the simulation's resistor values and a 6.2 V zener, the estimated trip points are about 53 V and 33 V. These do not suit a 25 V input and should be recalculated.
- **Schematic values:** most resistors are still labelled `R`. Add values and verify ratings.
- **Monitor labels:** from the simulation wiring, the stage originally labelled under-voltage behaves as over-voltage, and vice versa.
- **Fixed output:** a 7809 (9 V) stage was part of the earlier design, but the KiCad schematic shows only a 7812.

## 🗺 Roadmap

- [ ] Add component values to the schematic
- [ ] Redesign the negative channel
- [ ] Recalculate monitor thresholds
- [ ] Pass ERC and DRC, then respin the PCB with solder mask
- [ ] Record PCB measurements, including ripple and load regulation

## 📁 Repository structure

```text
├── docs/
│   └── images/        schematic, layout, board photo, simulation figures
└── hardware/
    ├── bom/           bill of materials
    ├── gerbers/       Gerber and drill files
    └── kicad/         KiCad project
```

## 🎓 What I learned

The project covered the full path from simulation to breadboard to a milled board, and showed how much performance, safety and cost depend on each other. The breadboard stage produced measurable results; the PCB still needs another revision, with solder mask and the fixes listed above.

## 👤 Author

**YOUR NAME**

**Supervisors:** Dr. A.B.M. Aowlad Hossain (Professor) and Mushfiqur Rahman Masuk (Lecturer)

Department of Electronics and Communication Engineering, Khulna University of Engineering & Technology · ECE 2200 · November 2024

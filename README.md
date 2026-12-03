# Design and Performance Analysis of an 8T SRAM Using Power-Gating Technique

An 8T SRAM cell with an NMOS **footer sleep transistor** in the ground path of the storage core, designed and simulated in **Cadence Virtuoso (Spectre)** using the **gpdk090 (90 nm)** library at VDD = 1 V, and compared against the basic 8T cell.

> Course project: VLSI System Design (BECE303L), School of Electronics Engineering, Vellore Institute of Technology, Vellore.
> Guide: Dr. Shelja, Assistant Professor, SENSE

**Author:** Bapanapalle Pranav (24BVD0210)

---

## Overview

In scaled technologies a large share of SRAM power is lost as leakage in cells that are only holding data. Lowering VDD reduces power but also reduces the noise margin. This project adds one NMOS sleep transistor (NM6) to a standard 8T cell (6T core + 2T decoupled read port):

| SLEEP | NM6 | Mode | Effect |
| --- | --- | --- | --- |
| 1 | ON | Active (read / write / hold) | Normal ground path, normal speed |
| 0 | OFF | Standby | Ground path cut, VGND floats, leakage drops |

Ground path of the core: `8T core → VGND → NM6 → GND`. The read port stays on the real ground.

## Key results (VDD = 1 V, 27 °C)

| Metric | Basic 8T | Power-gated 8T |
| --- | --- | --- |
| Write-1 delay | 6.661 ps | 17.25 ps |
| Write-0 delay | 8.992 ps | 9.03 ps |
| Read delay | 50.83 ps | 70.99 ps |
| Average power | 63.33 nW | 62.36 nW |
| Standby leakage | ≈ 59 nW | **43.42 nW** |
| Transistors | 8 | 9 |

- Leakage falls from 56.46 nW (SLEEP = 1) to 43.42 nW (SLEEP = 0), about **23 %** lower.
- Data is retained in standby, but the low node rises to about 0.41 V, so the margin is small.
- Layout passes **DRC (0 violations)** and **LVS**; post-layout waveforms follow pre-layout waveforms.

Full tables: [`results/performance_comparison.md`](results/performance_comparison.md)

## Circuit

| Basic 8T cell | Power-gated 8T cell |
| --- | --- |
| ![Basic 8T](images/fig01_basic_8T_schematic.png) | ![Power-gated 8T](images/fig02_power_gated_8T_schematic.png) |

## Simulation set-up

- Test bench with pulse sources on WBL, WBLB, WWL, RWL and SLEEP, 1 V supply, 10 fF load on RBL, 20 ps input rise time.
- 80 ns transient run: write (5 ns), read (22 ns), write (45 ns), read (62 ns).
- Delays measured between 50 % points; average power from 5 ns to 80 ns; leakage taken at 18 ns in hold and cross-checked with a DC operating-point analysis.

![Test bench](images/fig03_testbench.png)
![Transient simulation](images/fig04_transient_simulation.png)

## Layout and verification

![Layout](images/fig05_layout.png)

| Extracted view (Quantus) | LVS / DRC summary |
| --- | --- |
| ![Extracted](images/fig06a_extracted_view.png) | ![LVS](images/fig06b_LVS_DRC_summary.png) |

![Post-layout Q/Qbar](images/fig07a_postlayout_Q_Qbar.png)
![Post-layout read output](images/fig07b_postlayout_read_output.png)

## Hold test and noise margin

| SLEEP = 1 | SLEEP = 0 |
| --- | --- |
| ![Hold SLEEP=1](images/fig09_hold_SLEEP1.png) | ![Hold SLEEP=0](images/fig10_hold_SLEEP0.png) |

![Noise margin](images/fig11_noise_margin_dc_curve.png)

## Repository structure

```
8T-SRAM-Power-Gating/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 8T_SRAM_Power_Gating_Paper.docx / .pdf
│   └── 8T_SRAM_Power_Gating_Presentation.pptx / .pdf
├── images/          # schematics, layout, waveforms, figures from the paper
└── results/
    └── performance_comparison.md
```

## Documents

- Paper (IEEE-style): [PDF](docs/8T_SRAM_Power_Gating_Paper.pdf) | [DOCX](docs/8T_SRAM_Power_Gating_Paper.docx)
- Presentation: [PDF](docs/8T_SRAM_Power_Gating_Presentation.pdf) | [PPTX](docs/8T_SRAM_Power_Gating_Presentation.pptx)

## Tools

Cadence Virtuoso (Schematic, ADE L, Layout XL), Spectre, Quantus (extraction), gpdk090 PDK.

## Future work

- Delay, leakage and noise margin on the extracted (post-layout) view
- Sleep-transistor width / Vth sweeps; header vs footer vs both gating
- 4×4 or 8×8 array with a shared sleep signal (wake-up time)
- PVT corners and Monte-Carlo analysis

## License

Released under the [MIT License](LICENSE).

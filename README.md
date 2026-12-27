# Rocket Performance Analysis

From ideal nozzle equations to a machine learning surrogate for vacuum
specific impulse (Isp), in Python.

## Projects
| Folder | What it does |
|---|---|
| `01_calculator` | Ideal nozzle calculator using isentropic flow relations |
| `02_sweep` | 5,120 RocketCEA cases across four propellant pairs |
| `03_trade_study` | Compares propellants by Isp and density impulse |
| `04_surrogate` | Predicts CEA vacuum Isp with ML models |

A nozzle design and CFD study (project 5) is planned.

## Key results
- The calculator matches a Sutton & Biblarz worked example, and differs
  from CEA by 1.3% on average (6.05% at most) across the sweep.
- At 70 bar and expansion ratio 40, LOX/H2 has the highest peak Isp but the
  lowest density impulse. LOX/RP-1 has the highest density impulse.

| Pair | Peak Isp (s) | Peak density impulse (s·kg/L) |
|---|---|---|
| LOX/H2 | 455.1 | 184.5* |
| LOX/CH4 | 368.5 | 308.3 |
| LOX/RP-1 | 358.2 | 369.2 |
| LOX/Ethanol | 346.1 | 342.7 |

\*Highest within the sampled mixture ratios (3 to 8).

- A polynomial surrogate reproduced CEA's Isp with about 0.15 s mean error.

![Isp and density impulse](project3_study/results/fig_isp_vs_density_impulse.png)

## Run it
Open the notebooks in Google Colab, in numerical order. Projects 3 and 5 use
`propellant_sweep.csv` from project 2.

## Scope
All values are ideal theoretical performance, not real engine performance.
Built with AI assistance (Claude).

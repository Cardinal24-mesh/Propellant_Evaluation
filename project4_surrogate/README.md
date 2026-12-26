# Surrogate Model for Vacuum Isp

Can a simple model stand in for RocketCEA, including at chamber pressures
it has not seen?

**Inputs:** propellant pair, mixture ratio, chamber pressure, expansion ratio
**Target:** CEA vacuum Isp (s)

## Method
One model per propellant pair, using log pressure and log expansion ratio.
- Polynomial regression (degree 4)
- Neural network (two layers of 64 units)
- XGBoost (800 trees, depth 5)

Three tests: a random 80/20 split, all 70 bar cases held out
(interpolation), and all 300 bar cases held out (extrapolation).

## Results: mean / maximum error (s)
| Model | Random | 70 bar held out | 300 bar held out |
|---|---|---|---|
| Polynomial | 0.16 / 2.10 | 0.14 / 0.87 | 0.16 / 1.22 |
| Neural net | 0.17 / 1.78 | 0.19 / 0.92 | 0.28 / 2.65 |
| XGBoost | 0.18 / 2.25 | 1.09 / 2.54 | 0.51 / 1.36 |

XGBoost looks competitive on the random split but degrades on held-out
pressures. The polynomial is the best overall choice here.

![Error vs Mixture Ratio](error_vs_mr.png)

## Speed
| Model | Times faster than RocketCEA |
|---|---|
| Polynomial | ~100 |
| Neural net | ~30 |
| XGBoost | ~25 |

Measured in Colab on 500 LOX/RP-1 cases at 70 bar, expansion ratio 40. The
models predicted in one batch, while CEA ran case by case and also returned
c* and chamber temperature.

## Limitations
- Learns ideal CEA output, so it cannot predict real engine losses.
- Valid only for these four pairs and the sampled ranges.
- Extrapolation was tested at one pressure only.
- One random seed, with little hyperparameter tuning.

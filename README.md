# Slider-crank simulator

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/bielle-manivelle/

## What the tool does
Web simulator of a slider-crank mechanism (engines, compressors, pumps), in plain HTML / CSS / JavaScript (SVG animation and charts, no library).

Set the crank radius r, rod length L, offset e and rotation speed. The tool:
- **animates the mechanism** (crank, rod, piston, top and bottom dead centres), with a slider to pick the angle;
- plots the **input-output law** over one turn: piston position, velocity and acceleration versus crank angle (value on hover);
- gives the **stroke**, **maximum velocity** and **acceleration**, and **maximum rod angle**;
- flags a rod that is too short, a rod angle that is too large (piston side load), the **quick-return** effect of the offset, or a mechanism that locks.

## Formulas
| Quantity | Formula |
|---|---|
| Piston position | x(θ) = r·cos θ + √(L² − (r·sin θ − e)²) |
| Velocity, acceleration | exact derivatives of x(θ) at constant rotation speed |
| Dead centres | rod and crank aligned: x = √((L ± r)² − e²) |
| Stroke | √((L + r)² − e²) − √((L − r)² − e²) |

## Files
| File | Purpose |
|---|---|
| `bielle.js` | Calculation engine (testable with Node) |
| `index.html` | User interface, French / English |
| `tests/test.js` | Tests: stroke and dead centres, acceleration at dead centres, velocity and acceleration against numerical differentiation on 2,000 random cases, offset, locking |

```bash
node tests/test.js
```

## Limitations
Constant rotation speed; no force calculation (inertia, pressure) and no friction.

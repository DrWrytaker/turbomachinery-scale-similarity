# Scale Analysis for Closed-Loop Turbomachinery Testing

**ME302: Fluid Mechanics — Course Project**
Department of Mechanical Engineering, Indian Institute of Technology Kanpur

[![Course](https://img.shields.io/badge/Course-ME302-blue)]()
[![Institute](https://img.shields.io/badge/IIT-Kanpur-orange)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)]()

## 📌 Overview

This project determines the **maximum geometric scale** at which a turbomachine component prototype can be tested in a closed-loop, high-pressure flow facility, while simultaneously satisfying the target similarity conditions specified by the client (Company X):

- **Mach number:** M₄ = 0.5
- **Reynolds number:** Re₄ = 3.0 × 10⁶

at the test section, subject to two facility constraints:

1. **Structural constraint** — minimum static pressure ≥ 200 kPa anywhere in the rig
2. **Loop closure constraint** — p₀₅ ≥ p₀₁ (required for the throttle to restore inlet conditions)

The analysis couples isentropic flow relations, Reynolds-number similarity, and mass-conservation to derive a closed-form scale equation, which is then evaluated against the compressor's measured characteristic map to find the optimum operating point.

## 🎯 Key Result

| Parameter | Value |
|---|---|
| **Maximum scale, s** | **0.6385** |
| Model length, l_model | 127.69 mm |
| Test-section diameter, D₄ | 255.38 mm |
| Inlet stagnation pressure, p₀₁ | 211.51 kPa |
| Compressor pressure ratio, p₀₂/p₀₁ | 1.2105 |
| Compressor temperature ratio, T₀₂/T₀₁ | 1.0685 |
| Reference mass flow, ṁ_ref | 10.550 kg/s |
| Actual mass flow, ṁ | 22.023 kg/s |
| Static pressure at test section, p₄ | 212.60 kPa (binding constraint) |
| Duct 3→4 geometry | Nozzle (K = 0), semi-angle θ = −6.553° |

> **Binding constraint:** The minimum static-pressure limit at the test section is the active constraint, satisfied with only a **12.6 kPa (6.3%)** margin above the 200 kPa floor. The loop-closure condition is comfortably satisfied (p₀₅/p₀₁ = 1.133).

## 📊 Results Visualization

### Compressor Operating Point

The operating point corresponding to the maximum feasible scale lies at the highest-flow, lowest-pressure-ratio end of the compressor's measured characteristic curve.

![Compressor Characteristic Map](images/compressor_map.png)

### Sensitivity of Test-Section Pressure to Scale

Static pressure at the test section decreases as scale increases; the feasible region is bounded above by the 200 kPa structural limit.

![Sensitivity Analysis](images/sensitivity_plot.png)

## 🔬 Methodology

1. **Isentropic relations** at M₄ = 0.5 give the stagnation-to-static pressure and temperature ratios at the test section.
2. **Reynolds-number similarity** fixes the required momentum flux (ρ₄C₄) as a function of scale.
3. **Mass-flow/geometry coupling** shows that actual mass flow scales linearly with s: ṁ = 34.495·s kg/s.
4. Combining these with the compressor's reference mass-flow relation yields a **closed-form quadratic for s** in terms of the compressor operating point (P₀r, T₀r, ṁ_ref).
5. The formula is evaluated over **all 138 rows** of the compressor characteristic table; the point yielding the largest feasible s (subject to both constraints) is selected.
6. Duct losses (1.5% between stations 2–3, 5% between stations 4–5) and duct geometry (nozzle vs. diffuser) are incorporated to verify total-pressure balance around the loop.

## 📁 Repository Structure

```
.
├── README.md                          # This file
├── docs/
│   └── ME302_Project_Report.pdf       # Full project report (12 pages)
└── images/
    ├── compressor_map.png             # Compressor characteristic map with operating point
    └── sensitivity_plot.png           # Sensitivity of p₄ vs. scale
```

## 📖 Full Report

The complete report — including problem setup, governing equations, step-by-step calculations, station-by-station flow properties, discussion of binding constraints, sensitivity analysis, and practical experimental considerations — is available here:

📄 **[ME302_Project_Report.pdf](docs/ME302_Project_Report.pdf)**

## 🧮 Key Equations

**Reynolds number condition:**
```
ρ₄C₄ = Re·μ / l_model = 274.5 / s   kg/(m²·s)
```

**Mass flow vs. scale:**
```
ṁ = Re·μ·π·l_proto·s = 34.495·s   kg/s
```

**Scale equation** (solved against compressor map):
```
s² = C_Re · √(T₀₁·T₀r) · ṁ_ref / (0.985 · C_mdot · p_ref · P₀r)
```
where `C_Re = 9099.5 Pa/√K` and `C_mdot = 34.495 kg/s`.

## ⚙️ Assumptions

- Calorically perfect ideal gas (γ = 1.4, R = 287 J/(kg·K))
- Fully adiabatic facility downstream of the compressor
- One-dimensional, uniform flow at all stations
- Constant dynamic viscosity, μ = 1.83 × 10⁻⁵ Pa·s
- Straight duct between stations 3–4, no swirl/secondary flow
- Minimum static pressure occurs at the test section (flow accelerates 3→4)

## 👥 Authors

| Name | Roll No. |
|---|---|
| Krishna Goyal | 230575 |
| Preet Mehta | 230679 |
| Ayush Kiran Badguzar | 230259 |

**Instructor:** Prof. Tushar Sikroriya
**Submitted:** March 2026

## 📚 References

- Anderson, J. D. (2003). *Modern Compressible Flow*. McGraw-Hill.
- White, F. M. (2016). *Fluid Mechanics*. McGraw-Hill.
- Dixon, S. L., & Hall, C. A. (2014). *Fluid Mechanics and Thermodynamics of Turbomachinery*. Elsevier.
- ME302 Course Lecture Notes, IIT Kanpur, 2025–26.

## 📄 License

This project was submitted as part of coursework for ME302 at IIT Kanpur and is shared here for academic/portfolio purposes.

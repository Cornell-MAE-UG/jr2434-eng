---
layout: project
title: "Fluid Mechanical Dissection: STIHL FS 90R Trimmer"
description: System-level fluid-mechanical dissection, dimensionless flow analysis, venturi carburetor modeling, and geometric scaling study of a 28.4 cm³ 4-MIX string trimmer engine.
image: /assets/images/craftsman-trimmer-dissection.svg
imagealt: Conceptual diagram of a string trimmer power unit, shaft, and cutting head
---

## Project Overview

This project presents a fluid-mechanical dissection and engineering analysis of a **STIHL FS 90R** string trimmer power unit (**MAE 3230: Introductory Fluid Mechanics**, completed in collaboration with Joe Gavacs, Teddy Rauchway, Chris Weng, and Liam Alcalay). By disassembling the powerhead and mapping its internal flow paths—from the diaphragm carburetor and venturi throat through the 4-stroke cylinder and forced-air cooling shroud—we model the engine as an unsteady, compressible, deforming control volume and evaluate its operating flow regimes, fuel-metering pressure drops, wall-roughness effects, and geometric scaling tradeoffs.

### Engine Specifications

| Specification | Value |
| :--- | :--- |
| **Displacement ($V_d$)** | $28.4\text{ cm}^3$ ($38\text{ mm}$ bore $\times\ 25\text{ mm}$ stroke) |
| **Rated Power** | $0.95\text{ kW}$ at $7{,}000\text{ rpm}$ |
| **Fuel Mixture** | $50{:}1$ gasoline-to-oil ratio (4-MIX lubrication) |
| **Flow Path** | $\text{Air + Fuel} \longrightarrow \text{Carburetor} \longrightarrow \text{Cylinder} \longrightarrow \text{Clutch / Shaft / Head}$ |

<!-- Uncomment and update filename once you save your dissection photo to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/fs90r-disassembly-layout.jpg' | relative_url }}" alt="Disassembled components of the STIHL FS 90R string trimmer" style="max-width:100%;height:auto;" />
  <figcaption>Figure 1 - Full powerhead disassembly of the STIHL FS 90R trimmer showing the cylinder block, flywheel fan, recoil starter, muffler, and shroud.</figcaption>
</figure>
-->

---

## 4-Stroke Engine: Fluid-Mechanical Model

### Control Volume & 4-Step Cycle

The engine completes one thermodynamic power cycle every two crankshaft revolutions (four piston strokes) within a deforming control volume:

1. **Intake:** The piston descends, expanding the cylinder control volume so $P_{\text{cyl}} < P_{\text{atm}}$; the favorable pressure gradient ($\Delta P < 0$) draws the air-fuel charge past the intake valve.
2. **Compression:** Both valves seal and the piston performs boundary work to compress the trapped gas nearly adiabatically, raising pressure and temperature.
3. **Power:** Spark ignition adds heat rapidly; high-pressure combustion gas expands against the moving piston boundary, converting internal energy into shaft work.
4. **Exhaust:** The exhaust valve opens, driving an unsteady/choked blowdown phase before the rising piston sweeps residual exhaust gas out.

### Key Modeling Assumptions

- **Unsteady & Compressible Flow:** Pressure, temperature, density, and velocity vary continuously throughout the four-stroke cycle.
- **Viscous & Newtonian Fluid:** Air and combustion gases behave as Newtonian fluids with friction and boundary-layer losses along intake passages, valves, and cylinder walls.
- **1D Quasi-Steady Approximation:** Intake and exhaust flows are modeled primarily along the streamwise direction and treated as quasi-steady over short intervals to evaluate cycle-averaged performance.

---

## Flow Performance & Dimensionless Analysis

### Volumetric Flow Rate

Because a 4-stroke engine completes one intake stroke every two crankshaft revolutions, the cycle-averaged volumetric intake flow rate at wide-open throttle (WOT, $N = 7{,}000\text{ rpm}$) is:

$$V_d = \frac{\pi D^2 L}{4} = 28.35\text{ cm}^3, \qquad Q = \eta_v V_d \frac{N}{2}$$

- **Ideal Volumetric Flow ($\eta_v = 1.00$):** $Q \approx \mathbf{99.4\text{ L/min}}$
- **Realistic Volumetric Flow ($\eta_v = 0.80$):** $Q \approx \mathbf{79.5\text{ L/min}}$

*(Note: Actual intake flow pulses intermittently rather than remaining constant; these cycle-averaged values establish the baseline for dimensionless scaling.)*

### Dimensionless Numbers at WOT

Evaluating peak airflow at WOT through the intake passage gives:

$$U_2 = \frac{Q}{A_2} \approx \mathbf{20.8\text{ m/s}}$$

$$\text{Re} = \frac{\rho U_2 D_2}{\mu} \approx \mathbf{12{,}400} \quad (\text{Turbulent})$$

$$\text{Ma} = \frac{U_2}{c} \approx \mathbf{0.061} \quad (\text{Incompressible intake regime})$$

---

## Key Fluid-Mechanical Design Choices

- **Diaphragm Carburetor:** Uses pressure-driven fuel metering rather than a gravity-dependent float bowl, allowing the handheld trimmer to operate reliably at any orientation.
- **Positive-Displacement Fuel Pump:** Harnesses crankcase pressure fluctuations to drive fuel delivery at low flow rates without requiring a separate mechanical pump drive.
- **4-MIX Lubrication:** Circulates the $50{:}1$ gasoline-oil mixture through internal passages via crankcase pressure pulsations, eliminating a separate oil sump to reduce weight and orientation sensitivity.
- **Forced-Air Cooling:** An engine-driven flywheel fan forces ambient air across external cylinder fins, avoiding the mass and complexity of a liquid cooling circuit.

<!-- Uncomment and update filename once you save your carburetor/4-MIX diagram to assets/images/
<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/fs90r-4mix-carburetor.png' | relative_url }}" alt="Diaphragm carburetor and 4-MIX lubrication flow path" style="max-width:100%;height:auto;" />
  <figcaption>Figure 2 - Diaphragm carburetor and 4-MIX crankcase-driven lubrication circulation during upward and downward piston strokes.</figcaption>
</figure>
-->

---

## Venturi Pressure Reduction & Fuel Metering

Applying continuity and Bernoulli's equation (with head loss $\Delta p_L$) between the carburetor inlet ($D_1$) and venturi throat ($D_2$) governs the pressure drop that draws fuel through the jet:

$$A_1 U_1 = A_2 U_2 = Q, \qquad p_1 - p_2 = \frac{1}{2}\rho\left(U_2^2 - U_1^2\right) + \Delta p_L = \frac{8\rho Q^2}{\pi^2}\left(\frac{1}{D_2^4} - \frac{1}{D_1^4}\right)$$

$$Q_f = C_d A_f \sqrt{\frac{2(p_f - p_2)}{\rho_f}}$$

### Sensitivity to Throat Diameter

Evaluating the ideal pressure drop (neglecting losses) at $Q = 79.5\text{ L/min}$, $\rho = 1.2\text{ kg/m}^3$, and inlet diameter $D_1 = 18\text{ mm}$ ($U_1 = 5.21\text{ m/s}$):

| Throat Diameter ($D_2$) | Throat Velocity ($U_2$) | Ideal Pressure Reduction ($p_1 - p_2$) |
| :--- | :--- | :--- |
| **$10\text{ mm}$ (Baseline)** | $16.87\text{ m/s}$ | $154.5\text{ Pa}$ |
| **$8\text{ mm}$ ($-20\%$ diameter)** | $26.36\text{ m/s}$ | **$400.6\text{ Pa}$** ($+159\%$) |

Because $\Delta p \propto D_2^{-4}$, a $20\%$ reduction in venturi throat diameter increases the ideal pressure reduction by **$159\%$**, demonstrating how strongly throat sizing governs fuel-metering authority.

---

## Engineering Reflection: Surface Finish & Scaling Tradeoffs

### 1. Intake Surface Finish: Mirror-Smooth vs. Slightly Rough

At $\text{Re} \approx 12{,}400$, frictional head loss follows the Darcy–Weisbach relation $\Delta P = f\left(\frac{L}{D}\right)\frac{\rho U^2}{2}$:

- **Mirror-Smooth:** Minimizes viscous friction, but can allow liquid fuel films to accumulate along intake walls.
- **Slightly Rough:** Promotes near-wall turbulence that improves fuel atomization, dispersion, and air-fuel mixing.
- **Excessively Rough:** Increases frictional pressure drop and restricts volumetric airflow.
- **Design Balance:** A slightly textured intake surface offers the best compromise between fuel distribution, airflow efficiency, and engine performance.

### 2. Tradeoffs of a Larger Engine: Is It Worth It?

Scaling all linear engine dimensions by a geometric factor $\lambda$ reveals why larger engines are poorly suited for handheld trimmers:

- **Displacement & Mass:** $V_d \propto \lambda^3$ and engine mass $m \propto \lambda^3$.
- **Mean Piston Speed Limit:** $S_p = 2 S (N / 60)$; mechanical and breathing limits cap maximum speed at $N \propto 1/\lambda$.
- **Power & Power-to-Weight Scaling:**
  $$P_b = \text{BMEP} \cdot V_d \cdot \frac{N}{120} \propto \lambda^3 \cdot \frac{1}{\lambda} = \lambda^2 \implies \frac{P_b}{m} \propto \frac{\lambda^2}{\lambda^3} = \frac{1}{\lambda}$$

| Scaling Impact | Tradeoff |
| :--- | :--- |
| **Advantages** | Higher absolute torque and power; higher $\text{Re}$ reduces relative viscous wall friction; lower surface-area-to-volume ratio ($A_s / V_d$) improves thermal efficiency ($\eta_{\text{th}}$). |
| **Disadvantages** | Mass grows faster ($\lambda^3$) than power ($\lambda^2$); higher reciprocating inertia lowers max RPM; requires larger valves/ports to avoid choking ($\text{Ma} \to 0.5\text{–}0.6$); higher fuel consumption. |

**Verdict:** Scaling up is not worth it for a handheld trimmer. Increasing engine size degrades the power-to-weight ratio ($\propto 1/\lambda$) and ergonomics when $0.95\text{ kW}$ already satisfies virtually all handheld cutting loads.
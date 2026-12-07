---
layout: project
title: "Mechanics of Materials: Wrench Analysis"
description: A first-principles stress analysis of a wrench under an applied handle load.
image: /assets/images/wrench-mechanics-analysis.svg
imagealt: Free-body diagram of a wrench with an applied handle force and a highlighted section
---

## Conclusion/Analysis

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**

The FEM maximum normal stress ($59.04\text{ ksi}$ / $407.07\text{ MPa}$) is roughly **66% higher** than the analytical Euler–Bernoulli beam prediction ($35.56\text{ ksi}$ / $245.2\text{ MPa}$). Simple beam theory ($\sigma = Mc/I$) assumes a uniform prismatic bar clamped rigidly across its full cross-section and ignores local 3D geometry. In the 3D FEM model, torque is reacted through the smaller $3/8\text{ in}$ square drive stub, creating a sharp re-entrant corner (geometric discontinuity) at the drive-to-handle junction that produces a severe 3D stress concentration, compounded by combined bending and torsion/shear transfer through the drive neck.

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**

The FEM displacement ($0.508\text{ in}$ / $12.9\text{ mm}$) is about **20.5% larger** than the analytical tip deflection ($0.421\text{ in}$ / $10.69\text{ mm}$). Euler–Bernoulli beam theory treats the root at $x = 0$ as infinitely rigid and accounts only for pure bending deformation. In the 3D FEM model, the $3/8\text{ in}$ square drive stub and the lower $0.1\text{ in}$ unclamped neck twist and bend elastically under the $600\text{ in-lbf}$ torque, adding rotational root compliance that amplifies tip deflection—alongside transverse shear deformation and any additional overhang if measured past the $L = 16\text{ in}$ load line.

## Engineering Reflection: Final Design Evaluation

### 1. Performance Comparison: Baseline vs. Improved Design

The baseline M42 tool steel wrench failed two critical design requirements: it was too stiff to meet the minimum $1.0\text{ in}$ load-point deflection ($\delta = 0.421\text{ in}$ analytical; $0.460\text{ in}$ FEA) and too brittle to meet the fracture safety factor ($X_K = 1.06 < 2.0$). Transitioning to **17-4PH Stainless Steel (H1025)** with a longer, slender flex beam ($h = 0.32\text{ in}$, $b = 0.82\text{ in}$, load applied at $L = 24.00\text{ in}$) resolved both failure modes while maintaining comfortable margins across all four criteria:

| Design Metric | Requirement | Baseline (M42 Steel) | Improved (17-4PH H1025 FEA) | Status |
|---|---|---|---|---|
| Deflection ($\delta$) | $\ge 1.0\text{ in}$ | $0.460\text{ in}$ (FAIL) | $1.79\text{ in}$ ($45.36\text{ mm}$) | **PASS** |
| Max Normal Stress ($\sigma_{\max}$) | — | $59.0\text{ ksi}$ ($407\text{ MPa}$) | $40.81\text{ ksi}$ ($281.36\text{ MPa}$) | — |
| Static Safety Factor ($X_o$) | $\ge 2.0$ | $10.4$ (hand) | $3.55$ | **PASS** |
| Fracture Safety Factor ($X_K$) | $\ge 2.0$ | $1.06$ (FAIL) | $6.54$ | **PASS** |
| Fatigue Safety Factor ($X_S$) | $\ge 1.5$ | $4.22$ (hand) | $1.84$ | **PASS** |

### 2. Material and Geometric Tradeoffs

- **Material Selection:** M42 steel prioritizes extreme hardness and yield strength at the expense of fracture toughness, making it vulnerable to sudden brittle fracture from small surface flaws ($a = 0.04\text{ in}$). Precipitation-hardened **17-4PH (H1025)** trades excess yield strength for high fracture toughness ($K_{IC} = 106\text{ ksi}\sqrt{\text{in}}$) while retaining strong static ($\sigma_y = 145\text{ ksi}$) and fatigue ($S_f = 75\text{ ksi}$) resistance, plus inherent corrosion resistance for shop environments.
- **Cross-Sectional Optimization:** Because cantilever bending deflection scales as $\delta \propto L^3 / (b h^3)$ while maximum bending stress scales as $\sigma \propto T / (b h^2)$, reducing the in-plane width $h$ to $0.32\text{ in}$ and extending the lever arm to $L = 24.00\text{ in}$ dramatically increased deflection sensitivity. Increasing the out-of-plane thickness $b$ to $0.82\text{ in}$ simultaneously kept peak bending stress at $40.81\text{ ksi}$—safely below the $50\text{ ksi}$ threshold required for $X_S \ge 1.5$.
- **Ergonomics:** Extending the lever arm to $24.00\text{ in}$ with a $4.00\text{ in}$ long, $\varnothing 1.00\text{ in}$ cylindrical grip lowers the required hand force at rated torque ($600\text{ in-lbf}$) to a manageable $25.00\text{ lbf}$ ($111.21\text{ N}$).

### 3. FEA Verification and Modeling Insights

- **Eliminating Stress Singularities:** Initial FEA iterations with sharp $90^\circ$ corners at the base of the $3/8\text{ in}$ square drive produced artificial stress singularities exceeding $1{,}450\text{ MPa}$ (and climbing to $2{,}337\text{ MPa}$ upon mesh refinement). Adding a smooth base fillet ($R = 0.06\text{--}0.08\text{ in}$), rounding the vertical drive corners, and restricting the Fixed Support strictly to the upper vertical drive faces eliminated the numerical singularity.
- **Agreement with Beam Theory:** Once the drive singularity was resolved, peak tensile ($+281.36\text{ MPa}$) and compressive ($-278.09\text{ MPa}$) stresses became nearly symmetric and shifted to the root of the flex beam—directly matching Euler-Bernoulli beam theory predictions.
- **Load Application:** Applying the $111.21\text{ N}$ lateral load as an X-component force distributed over the cylindrical grip face avoided artificial point-load stress concentrations while accurately representing a user's palm grip.

### 4. Limitations and Future Improvements

- **Model Assumptions:** This analysis assumes linear elastic, quasi-static loading and idealized boundary conditions. In practice, socket-to-drive contact creates localized bearing stresses, and surface roughness from machining or forging can reduce the effective fatigue endurance limit $S_f$ below smooth-specimen handbook values.
- **Future Optimization:** Because bending moment decreases linearly from the drive head to the grip, tapering the flex beam width $h$ along its length (approximating a constant-stress cantilever) could reduce overall mass and material cost while preserving the same $\ge 1.0\text{ in}$ deflection and safety margins.

---
layout: project
title: "Mechanics of Materials: Wrench Analysis"
description: First-principles analytical design, CAD modeling, and ANSYS FEA validation of a 600 in-lbf beam-style torque wrench.
image: /assets/images/Torque Wrench Image.png
imagealt: Beam-style torque wrench
---

## Project Overview

This project focuses on the mechanical redesign and finite element validation of a beam-style torque wrench rated for $T = 600\text{ in-lbf}$ (MAE 3270: Mechanics of Engineering Materials). Unlike click-type wrenches, a beam-style torque wrench relies on controlled elastic bending of its main shaft to visually indicate applied torque against a reference scale. The objective was to evaluate a failing M42 tool steel baseline design using Euler–Bernoulli beam theory and ANSYS Mechanical, then iterate on both material selection and 3D geometry to satisfy all deflection, static yield, fracture mechanics, and fatigue constraints simultaneously.

### Design Requirements

At the rated torque of $T = 600\text{ in-lbf}$ (assuming a worst-case surface flaw depth of $a = 0.04\text{ in}$):

| Constraint | Requirement | Governing Equation |
| :--- | :--- | :--- |
| **Load-Point Deflection ($\delta$)** | $\ge 1.0\text{ in}$ | $\delta = \dfrac{F L^3}{3 E I}$ |
| **Static Yield Safety Factor ($X_o$)** | $\ge 2.0$ | $X_o = \dfrac{\sigma_y}{\sigma_{\max}}$ |
| **Fracture Safety Factor ($X_K$)** | $\ge 2.0$ | $X_K = \dfrac{K_{IC}}{1.12\,\sigma_{\max}\sqrt{\pi a}}$ |
| **Fatigue Safety Factor ($X_S$)** | $\ge 1.5$ | $X_S = \dfrac{S_f}{\sigma_{\max}}$ |

---

## Baseline Design Analysis (M42 Tool Steel)

The baseline wrench is modeled as a uniform rectangular cantilever beam of length $L = 16.0\text{ in}$, in-plane width $h = 0.45\text{ in}$, and out-of-plane thickness $b = 0.50\text{ in}$, coupled to a $3/8\text{ in}$ square drive ($0.50\text{ in}$ tall, with the upper $0.40\text{ in}$ clamped). It is fabricated from **M42 Tool Steel** ($E = 32\text{ Msi}$, $\nu = 0.29$).

### Analytical Calculations

For a rated torque $T = 600\text{ in-lbf}$ applied at $L = 16.0\text{ in}$, the required hand force is:

$$F = \frac{T}{L} = \frac{600\text{ in-lbf}}{16.0\text{ in}} = 37.5\text{ lbf}$$

With the area moment of inertia $I = \frac{1}{12} b h^3 = \frac{1}{12}(0.50)(0.45)^3 = 3.797 \times 10^{-3}\text{ in}^4$:

- **Tip Deflection:** $\delta = \dfrac{F L^3}{3 E I} = \mathbf{0.421\text{ in}}$ ($10.69\text{ mm}$) — **FAIL** ($< 1.0\text{ in}$)
- **Maximum Normal Stress:** $\sigma_{\max} = \dfrac{M c}{I} = \dfrac{6 T}{b h^2} = \mathbf{35.56\text{ ksi}}$ ($245.2\text{ MPa}$)
- **Safety Factors:** $X_o = 10.4$ (PASS), $X_K = \mathbf{1.06}$ (**FAIL**), $X_S = 4.22$ (PASS)

### Baseline FEM Verification & Analysis

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**

The FEM maximum normal stress ($59.04\text{ ksi}$ / $407.07\text{ MPa}$) is roughly **66% higher** than the analytical Euler–Bernoulli beam prediction ($35.56\text{ ksi}$ / $245.2\text{ MPa}$). Simple beam theory ($\sigma = Mc/I$) assumes a uniform prismatic bar clamped rigidly across its full cross-section and ignores local 3D geometry. In the 3D FEM model, torque is reacted through the smaller $3/8\text{ in}$ square drive stub, creating a sharp re-entrant corner (geometric discontinuity) at the drive-to-handle junction that produces a severe 3D stress concentration, compounded by combined bending and torsion/shear transfer through the drive neck.

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**

The M42 Steel FEM displacement ($0.460\text{ in}$ / $11.69\text{ mm}$) is about **9.3% larger** than the analytical tip deflection ($0.421\text{ in}$ / $10.69\text{ mm}$). Euler–Bernoulli beam theory treats the root at $x = 0$ as infinitely rigid and accounts only for pure bending deformation. In the 3D FEM model, the $3/8\text{ in}$ square drive stub and the lower $0.10\text{ in}$ unclamped neck twist and bend elastically under the $600\text{ in-lbf}$ torque, adding rotational root compliance that amplifies tip deflection alongside transverse shear deformation.

<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/baseline deformation.png' | relative_url }}" alt="Baseline M42 torque wrench directional deformation plot" style="max-width:100%;height:auto;" />
  <figcaption>Baseline M42 wrench ANSYS directional deformation result.</figcaption>
</figure>

<figure style="text-align:center; margin-top:1.25rem;">
  <img src="{{ '/assets/images/baseline stress 1.png' | relative_url }}" alt="Baseline M42 torque wrench normal stress plot" style="max-width:100%;height:auto;" />
  <figcaption>Baseline M42 wrench normal stress result.</figcaption>
</figure>

<figure style="text-align:center; margin-top:1.25rem;">
  <img src="{{ '/assets/images/baseline stress 2.png' | relative_url }}" alt="Baseline M42 torque wrench stress concentration at the square drive" style="max-width:100%;height:auto;" />
  <figcaption>Baseline M42 wrench close-up showing the stress concentration at the drive-to-handle junction.</figcaption>
</figure>

---

## Improved Design: Material & Geometry

To achieve $\delta \ge 1.0\text{ in}$ while raising $X_K$ above $2.0$ and maintaining $X_S \ge 1.5$, the wrench was redesigned in **Autodesk Fusion** using **17-4PH Stainless Steel (H1025)**.

### Material Properties: 17-4PH Stainless Steel (H1025)

| Property | Value |
| :--- | :--- |
| **Young's Modulus ($E$)** | $30.0\text{ Msi}$ ($206.84\text{ GPa}$) |
| **Poisson's Ratio ($\nu$)** | $0.275$ |
| **Yield Strength ($\sigma_y$)** | $145\text{ ksi}$ ($1{,}000\text{ MPa}$) |
| **Fracture Toughness ($K_{IC}$)** | $106\text{ ksi}\sqrt{\text{in}}$ |
| **Fatigue Endurance Limit ($S_f$)** | $75\text{ ksi}$ ($517\text{ MPa}$) |
| **Density ($\rho$)** | $0.282\text{ lb/in}^3$ ($7{,}806\text{ kg/m}^3$) |

### Geometric Parameters

- **Drive Head:** $\varnothing 0.75\text{ in}$ rounded head with a $3/8\text{ in}$ ($0.375 \times 0.375\text{ in}$) square drive, rounded vertical corners, and a $R = 0.06\text{–}0.08\text{ in}$ base fillet to eliminate sharp-corner singularities.
- **Flex Beam:** Slender rectangular section with width $h = 0.32\text{ in}$, thickness $b = 0.82\text{ in}$, and length $22.00\text{ in}$, blended into the head with generous shoulder fillets.
- **Cylindrical Handle Grip:** $4.00\text{ in}$ long, $\varnothing 1.00\text{ in}$ ($R = 0.50\text{ in}$) ergonomic grip attached to the end of the flex beam ($26.00\text{ in}$ total length), placing the load midpoint at $L = 24.00\text{ in}$ with a required hand force of $F = 600 / 24.00 = 25.00\text{ lbf}$ ($111.21\text{ N}$).

<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/Torque Wrench Image.png' | relative_url }}" alt="CAD model of the redesigned torque wrench" style="max-width:100%;height:auto;" />
  <figcaption>Torque Wrench Image</figcaption>
</figure>

---

## ANSYS FEA Validation

The finalized CAD model was imported into ANSYS Mechanical as a `.step` file with custom `17-4PH H1025` material properties. A **Fixed Support** was applied strictly to the eight vertical faces (four flat sides and four rounded corners) of the square drive above the base fillet, leaving the fillet transition free to deform. The $111.21\text{ N}$ lateral load was applied as an X-component force distributed uniformly across the cylindrical grip face.

<figure style="text-align:center; margin-top:1rem;">
  <img src="{{ '/assets/images/updated deformation.png' | relative_url }}" alt="ANSYS directional deformation plot of the updated 17-4PH torque wrench" style="max-width:100%;height:auto;" />
  <figcaption>Updated 17-4PH H1025 torque wrench ANSYS directional deformation result.</figcaption>
</figure>

<figure style="text-align:center; margin-top:1.25rem;">
  <img src="{{ '/assets/images/updated stress.png' | relative_url }}" alt="ANSYS normal stress plot of the updated 17-4PH torque wrench" style="max-width:100%;height:auto;" />
  <figcaption>Updated 17-4PH H1025 torque wrench ANSYS normal stress result near the flex beam root.</figcaption>
</figure>

### Final Safety Factor Verification

Converting the ANSYS peak normal stress ($\sigma_{\max} = 281.36\text{ MPa}$) and deflection ($\delta = 45.355\text{ mm}$) to imperial units gives $\sigma_{\max} = 40.81\text{ ksi}$ and $\delta = 1.79\text{ in}$:

$$X_o = \frac{145\text{ ksi}}{40.81\text{ ksi}} = \mathbf{3.55} \quad (\ge 2.0\text{ PASS})$$

$$K_I = 1.12(40.81\text{ ksi})\sqrt{\pi(0.04\text{ in})} = 16.20\text{ ksi}\sqrt{\text{in}} \implies X_K = \frac{106}{16.20} = \mathbf{6.54} \quad (\ge 2.0\text{ PASS})$$

$$X_S = \frac{75\text{ ksi}}{40.81\text{ ksi}} = \mathbf{1.84} \quad (\ge 1.5\text{ PASS})$$

---

## Engineering Reflection: Final Design Evaluation

### 1. Performance Comparison: Baseline vs. Improved Design

The baseline M42 tool steel wrench failed two critical design requirements: it was too stiff to meet the minimum $1.0\text{ in}$ load-point deflection ($\delta = 0.421\text{ in}$ analytical; $0.460\text{ in}$ FEA) and too brittle to meet the fracture safety factor ($X_K = 1.06 < 2.0$). Transitioning to **17-4PH Stainless Steel (H1025)** with a longer, slender flex beam ($h = 0.32\text{ in}$, $b = 0.82\text{ in}$, load applied at $L = 24.00\text{ in}$) resolved both failure modes while maintaining comfortable margins across all four criteria:

| Design Metric | Requirement | Baseline (M42 Steel) | Improved (17-4PH H1025 FEA) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Deflection ($\delta$)** | $\ge 1.0\text{ in}$ | $0.460\text{ in}$ (FAIL) | $1.79\text{ in}$ ($45.36\text{ mm}$) | **PASS** |
| **Max Normal Stress ($\sigma_{\max}$)** | — | $59.0\text{ ksi}$ ($407\text{ MPa}$) | $40.81\text{ ksi}$ ($281.36\text{ MPa}$) | — |
| **Static Safety Factor ($X_o$)** | $\ge 2.0$ | $10.4$ (hand) | $3.55$ | **PASS** |
| **Fracture Safety Factor ($X_K$)** | $\ge 2.0$ | $1.06$ (FAIL) | $6.54$ | **PASS** |
| **Fatigue Safety Factor ($X_S$)** | $\ge 1.5$ | $4.22$ (hand) | $1.84$ | **PASS** |
{: .comparison-table}

### 2. Material and Geometric Tradeoffs

- **Material Selection:** M42 steel prioritizes extreme hardness and yield strength at the expense of fracture toughness, making it vulnerable to sudden brittle fracture from small surface flaws ($a = 0.04\text{ in}$). Precipitation-hardened **17-4PH (H1025)** trades excess yield strength for high fracture toughness ($K_{IC} = 106\text{ ksi}\sqrt{\text{in}}$) while retaining strong static ($\sigma_y = 145\text{ ksi}$) and fatigue ($S_f = 75\text{ ksi}$) resistance, plus inherent corrosion resistance for shop environments.
- **Cross-Sectional Optimization:** Because cantilever bending deflection scales as $\delta \propto L^3 / (b h^3)$ while maximum bending stress scales as $\sigma \propto T / (b h^2)$, reducing the in-plane width $h$ to $0.32\text{ in}$ and extending the lever arm to $L = 24.00\text{ in}$ dramatically increased deflection sensitivity. Increasing the out-of-plane thickness $b$ to $0.82\text{ in}$ simultaneously kept peak bending stress at $40.81\text{ ksi}$—safely below the $50\text{ ksi}$ threshold required for $X_S \ge 1.5$.
- **Ergonomics:** Extending the lever arm to $24.00\text{ in}$ with a $4.00\text{ in}$ long, $\varnothing 1.00\text{ in}$ cylindrical grip lowers the required hand force at rated torque ($600\text{ in-lbf}$) to a manageable $25.00\text{ lbf}$ ($111.21\text{ N}$).

### 3. FEA Verification and Modeling Insights

- **Eliminating Stress Singularities:** Initial FEA iterations with sharp $90^\circ$ corners at the base of the $3/8\text{ in}$ square drive produced artificial stress singularities exceeding $1{,}450\text{ MPa}$ (and climbing to $2{,}337\text{ MPa}$ upon mesh refinement). Adding a smooth base fillet ($R = 0.06\text{–}0.08\text{ in}$), rounding the vertical drive corners, and restricting the Fixed Support strictly to the upper vertical drive faces eliminated the numerical singularity.
- **Agreement with Beam Theory:** Once the drive singularity was resolved, peak tensile ($+281.36\text{ MPa}$) and compressive ($-278.09\text{ MPa}$) stresses became nearly symmetric and shifted to the root of the flex beam—directly matching Euler–Bernoulli beam theory predictions.
- **Load Application:** Applying the $111.21\text{ N}$ lateral load as an X-component force distributed over the cylindrical grip face avoided artificial point-load stress concentrations while accurately representing a user's palm grip.

### 4. Limitations and Future Improvements

- **Model Assumptions:** This analysis assumes linear elastic, quasi-static loading and idealized boundary conditions. In practice, socket-to-drive contact creates localized bearing stresses, and surface roughness from machining or forging can reduce the effective fatigue endurance limit $S_f$ below smooth-specimen handbook values.
- **Future Optimization:** Because bending moment decreases linearly from the drive head to the grip, tapering the flex beam width $h$ along its length (approximating a constant-stress cantilever) could reduce overall mass and material cost while preserving the same $\ge 1.0\text{ in}$ deflection and safety margins.
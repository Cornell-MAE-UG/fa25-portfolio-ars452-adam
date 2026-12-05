---
layout: default
title: 3/8" Drive Indicating Torque Wrench Design & FEA
---

# 3/8" Drive Horizontally Indicating Torque Wrench Design & FEA

**Course:** MAE 3270 — Mechanics of Solids (Cornell University)  
**Rated Torque:** 600 in-lbf (50 ft-lbf), fully reversed for 10<sup>5</sup> cycles  
**Tools Used:** Autodesk Inventor / SolidWorks, ANSYS Mechanical (Static Structural), Granta EduPack, MATLAB

---

## Project Overview & Design Requirements

The objective of this project was to design, analyze, and validate a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for **600 in-lbf** (`±600 in-lbf` fully reversed over `10^5` cycles). Unlike a click-type wrench, an indicating torque wrench transduces applied torque via the elastic deflection of its main beam relative to an unloaded indicator rod.

To maximize measurement sensitivity while preventing yielding, brittle fracture, or fatigue failure, the final design had to satisfy four hard engineering constraints alongside weight, cost, and sustainability goals:

| Requirement | Target Specification | Final Design Performance | Status |
| :--- | :--- | :--- | :--- |
| **Load-Point Deflection (&delta;)** | &ge; 1.00 in | **1.004 in** | **Pass** |
| **Static Yield Safety Factor (X<sub>o</sub>)** | &ge; 2.0 | **2.80** | **Pass** |
| **Crack Growth Safety Factor (X<sub>K</sub>)** *(a = 0.04 in)* | &ge; 2.0 | **2.76** | **Pass** |
| **Fatigue Safety Factor (X<sub>S</sub>)** *(10<sup>5</sup> cycles, R = -1)* | &ge; 1.5 | **1.64** | **Pass** |
| **Wrench Sensitivity** | Maximize | **1.67 &times; 10<sup>-3</sup> in/(in-lbf)** | Verified |
| **Raw Material Cost** | Minimize (&lt; $6.26 baseline) | **$2.86** *(1.43 lbm)* | **Pass** |

---

## 5.1 Baseline Design Analysis

Before iterating on geometry and material selection, a baseline rectangular wrench (**M42 Tool Steel**, `L = 16.0 in`, `b = 0.50 in`, `h = 0.45 in`) was evaluated analytically and via 3D Finite Element Analysis (FEA) in ANSYS Static Structural.

### 5.1.1 Analytical Hand Calculations vs. Baseline FEM

* **Applied Lateral Force:** `P = M / L = (600 in-lbf) / (16.0 in) = 37.5 lbf`
* **Area Moment of Inertia:** `I = (b * h³) / 12 = (0.50 in)(0.45 in)³ / 12 = 3.80 × 10⁻³ in⁴`
* **Max Normal Bending Stress (Hand):** `&sigma;_max = (M * c) / I = 6M / (b * h²) = 35.56 ksi` *(ANSYS bar probe: `35.51 ksi` at Node 3423; drive-neck peak: `96.16 ksi`)*
* **Load-Point Deflection (Hand):** `&delta; = (P * L³) / (3 * E * I) = 0.421 in` *(ANSYS FEM: `0.467 in` — fails the `1.00 in` minimum)*
* **Baseline Safety Factors:**
  * Static Strength (`S_u = 370 ksi`): `X_o = 370 / 35.56 = 10.4` *(Pass)*
  * Crack Growth (`K_IC = 15 ksi√in`, `a = 0.04 in`, `Y = 1.12`): `K_I = 14.12 ksi√in` &rarr; `X_K = 15 / 14.12 = 1.06` *(Fails `< 2.0`)*
  * Fatigue (`S_f = 150 ksi` at `10^5` cycles): `X_S = 150 / 35.56 = 4.22` *(Pass)*
* **Baseline Weight & Cost:** `W = 1.04 lbm`, Material Cost = `$6.26` (`$6.00/lbm`)

![Baseline FEM Total Deformation and Normal Stress](images/baseline-fem.png)

### 5.1.2 Comparison of Hand Calculations and FEM Results

1. **Maximum Normal Stress Comparison:**  
   The maximum normal stress probed along the baseline handle beam in ANSYS was **35.51 ksi** (`Node 3423`) near the fixed drive root, compared to **35.56 ksi** from Euler–Bernoulli beam theory—a **0.14% difference**. However, the global maximum normal stress across the entire solid model reached **96.16 ksi** at the filleted transition between the square drive and the top face of the bar. This discrepancy occurs because hand calculations idealize the cantilever as rigidly clamped across its entire cross-section at the drive centerline, whereas the 3D FEM constrains the upper `0.40 in` of the elevated 3/8-inch square drive walls. Transferring the `600 in-lbf` moment down through that narrower vertical drive neck induces a localized geometric stress concentration at the drive-to-bar fillet.

2. **Load-Point Displacement Comparison:**  
   The analytical Euler–Bernoulli calculation predicted a tip deflection of **0.421 in**, while the ANSYS FEM simulation produced **0.467 in** (a **10.3% difference**). Because the FEM boundary condition constrains only the upper `0.40 in` of the square drive rather than clamping the beam cross-section directly, the lower `0.10 in` neck of the drive undergoes slight elastic torsion and local bending under load. Over the `16.0 in` lever arm, this small root rotation amplifies into additional tip displacement alongside minor contributions from the bar overhang past the drive centerline and 3D shear compliance.

---

## 5.2 Final Torque Wrench Design

To satisfy both the **&ge; 1.00 in** deflection target and the **&ge; 2.0** fracture toughness requirement while cutting raw material cost by more than half, the lever arm was extended and the cross-section was refined using **AISI 4340 low-alloy steel**.

### 5.2.1 Final Design Results

#### 1. CAD Geometry & Key Dimensions
* **Overall Bar Length:** `22.00 in` *(effective moment arm from drive centerline to load face: `21.75 in`)*
* **Handle Cross-Section:** Width `b = 0.54 in`, Thickness (bending plane) `h = 0.42 in`
* **Square Drive:** `0.38 in × 0.38 in` (`3/8 in` standard drive), total height `0.50 in` above the bar with `0.05 in`–`0.06 in` root fillets to mitigate stress concentrations

![CAD Model Top Drive Detail](images/cad-drive-top.png)
![CAD Model Side Profile and Overall Dimensions](images/cad-dimensions.png)

---

#### 2. Material Selection & Mechanical Properties
The material selected for the final wrench is **Low-Alloy Steel, AISI 4340 (Oil Quenched & Tempered at 425&deg;C)** for its high yield strength, fatigue endurance, fracture toughness, and low raw material cost. It maintains a standard steel density (**&rho; = 0.2835 lbm/in&sup3;**) and high elastic stiffness (**E = 30.3 Msi**), enabling a slender, lightweight handle cross-section that achieves the required `1.00 in` indicator deflection without yielding or cracking.

| Property (Granta EduPack) | Range | Midpoint Value Used |
| :--- | :--- | :--- |
| **Density (&rho;)** | 0.282 – 0.285 lbm/in&sup3; | **0.2835 lbm/in&sup3;** |
| **Young's Modulus (E)** | 29.7 – 30.9 &times; 10<sup>6</sup> psi | **30.3 Msi** |
| **Poisson's Ratio (&nu;)** | 0.285 – 0.295 | **0.29** |
| **Yield Strength (S<sub>y</sub>)** | 178 – 218 ksi | **198 ksi** |
| **Ultimate Tensile Strength (S<sub>ut</sub>)** | 191 – 235 ksi | **213 ksi** |
| **Elongation** | 8 – 12 % strain | **10 %** |
| **Fracture Toughness (K<sub>IC</sub>)** | 71.9 – 82.8 ksi&radic;in | **77.35 ksi&radic;in** |
| **Fatigue Strength (S<sub>f</sub> at 10<sup>5</sup> cycles, R = -1)** | ~100 – 132 ksi *(S-N curve)* | **116 ksi** |
| **Fatigue Strength (S<sub>f</sub> at 10<sup>7</sup> cycles, R = -1)** | 75.3 – 87.0 ksi | **81.15 ksi** |

![Granta EduPack Mechanical Properties for AISI 4340 at 425C](images/granta-mechanical-425c.png)

---

#### 3. FEM Loads & Boundary Conditions
The wrench is modeled as a single 3D solid body in ANSYS Static Structural. **Fixed Supports** are applied to the upper **0.40 in** of all four vertical faces of the 3/8-inch square drive to simulate full engagement inside a socket. A lateral **Force of 27.586 lbf** is applied in the `-z` direction on the opposite end face of the handle (`21.75 in` from the drive centerline), generating the required **600 in-lbf** counterclockwise torque about the drive's central `y`-axis.

![ANSYS Loads and Boundary Conditions](images/fem-boundary-conditions.png)

---

#### 4. FEM Normal Stress Contour Plot
Probing along the length of the handle confirms a clean linear bending stress gradient from the fixed drive root to the free tip (`70,677 psi` &rarr; `36,088 psi` &rarr; `29,527 psi` &rarr; `18,591 psi` &rarr; `6,780.3 psi` &rarr; `1,535.6 psi`).

![ANSYS Normal Stress Full Wrench Contour](images/fem-stress-full.png)
![ANSYS Normal Stress Drive Fillet Detail](images/fem-stress-detail.png)

---

#### 5. Summary of FEM Results & Safety Factor Verification
From the ANSYS Static Structural simulation, the maximum total deformation at the load point is **1.004 in**, exceeding the `1.00 in` minimum deflection requirement and providing a wrench sensitivity of:

```text
Sensitivity = 1.004 in / 600 in-lbf = 1.67 × 10⁻³ in/(in-lbf)

---
layout: project 
title: Materials Design Project
description: Design and Analysis of a Torque Wrench Given Parameters
image: assets/images/GUARD.png

---

# Torque Wrench Design & Finite Element Analysis (FEA)

## 5.1 Baseline Analysis

### 5.1.1 Hand Calculations

1. **Applied Load ($P$)**
   $$P = \frac{M}{L} = \frac{600\text{ in}\cdot\text{lbf}}{16\text{ in}} = 37.5\text{ lbf}$$

2. **Cross-Sectional & Stress Properties**
   * **Moment of Inertia ($I$):**
     $$I = \frac{bh^3}{12} = \frac{(0.50\text{ in})(0.45\text{ in})^3}{12} = 3.80 \times 10^{-3}\text{ in}^4$$
   * **Neutral Axis Distance ($c$):**
     $$c = \frac{h}{2} = \frac{0.45\text{ in}}{2} = 0.225\text{ in}$$
   * **Maximum Normal Bending Stress ($\sigma_{\max}$):**
     $$\sigma_{\max} = \frac{Mc}{I} = \frac{6M}{bh^2} = \frac{6(600\text{ in}\cdot\text{lbf})}{(0.50\text{ in})(0.45\text{ in})^2} = \mathbf{35.56\text{ ksi}}$$
   * **Load Point Deflection ($\delta$):**
     $$\delta = \frac{PL^3}{3EI} = \frac{4ML^2}{Ebh^3} = \frac{4(600\text{ in}\cdot\text{lbf})(16\text{ in})^2}{(30 \times 10^6\text{ psi})(0.50\text{ in})(0.45\text{ in})^3} = 0.421\text{ in} \quad (\text{vs. } 1\text{ in limit} \rightarrow \text{Fails})$$

3. **Safety Factors**
   * **Static Strength Safety Factor ($X_y$):**
     $$X_y = \frac{S_y}{\sigma_{\max}} = \frac{370\text{ ksi}}{35.556\text{ ksi}} = \mathbf{10.4} \ge 2.0 \quad (\text{Passes})$$
   * **Crack Growth / Fracture Safety Factor ($X_{K}$):**
     $$K_I = Y \sigma_{\max} \sqrt{\pi a} = (1.12)(35.556\text{ ksi})\sqrt{\pi(0.04\text{ in})} = 14.117\text{ ksi}\sqrt{\text{in}}$$
     $$X_K = \frac{K_{IC}}{K_I} = \frac{15\text{ ksi}\sqrt{\text{in}}}{14.117\text{ ksi}\sqrt{\text{in}}} = \mathbf{1.06} < 2.0 \quad (\text{Fails})$$
   * **Fatigue Stress Safety Factor ($X_f$):**
     $$X_f = \frac{S_f}{\sigma_a} = \frac{150\text{ ksi}}{35.556\text{ ksi}} = \mathbf{4.22} \ge 1.5 \quad (\text{Passes})$$

4. **Weight & Cost**
   * **Volume ($V$)** *(assumed to be a perfect rectangular prism)*:
     $$V = L \cdot b \cdot h = (16\text{ in})(0.50\text{ in})(0.45\text{ in}) = 3.60\text{ in}^3$$
   * **Weight ($W$):**
     $$W = \rho V = (0.29\text{ lb/in}^3)(3.60\text{ in}^3) = \mathbf{1.04\text{ lb}}$$
   * **Price:**
     $$\text{Price} = (\$6.00/\text{lb})(1.04\text{ lb}) = \mathbf{\$6.26}$$

---

### 5.1.2 FEA Results & Discussion

> **Simulation Summary (ANSYS Static Structural):**
> * **Total Deformation:** `0.4667 in` Max (at tip) | `0 in` Min (at fixed drive)
> * **Normal Stress (Z-Axis):** `96,156 psi` Max (global) | `35,511 psi` (Node 3423 near fixed drive)

![Total Deformation Plot](path/to/total_deformation.png)
![Normal Stress Plot](path/to/normal_stress.png)

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**
> The maximum normal stress for the FEM was **35.51 ksi** (`35,511 psi`) at the portion of the rod near the fixed drive, which closely matches the hand-calculated bending stress of **35.56 ksi**. However, the global maximum stress for the entire wrench was **96.16 ksi** (`96,156 psi`). This occurs because of stress concentrations at the sharp geometric transition/fillet between the drive head and the handle, whereas Euler-Bernoulli hand calculations only account for pure bending in a uniform cross-section.

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**
> The hand-calculated displacement was **0.421 inches**, while the FEM displacement was **0.467 inches**. This represents a difference of approximately **10.3%** (likely due to additional compliance/deformation within the square drive neck and shear deformation not captured by simple beam bending theory).

---

## 5.2 Design Iteration & Material Selection

### 5.2.1 Redesign & Simulation Setup

1. **Updated Geometry**
   * **Handle Cross-Section:** $0.75\text{ in}$ height $\times$ $0.38\text{ in}$ width
   * **Drive Head:** $0.38\text{ in}$ square drive, $0.50\text{ in}$ total height ($0.40\text{ in}$ flat engagement length), $0.06\text{ in}$ / $0.05\text{ in}$ chamfers/fillets
   * **Length:** $22.00\text{ in}$

   ![CAD Side View](path/to/cad_side_view.png)
   ![CAD Top View](path/to/cad_top_view.png)

2. **Material Selection: Low Alloy Steel, AISI 4340 (Oil Quenched & Tempered at $650^\circ\text{C}$)**

   | Property | Value | Unit |
   | :--- | :--- | :--- |
   | **Density** | $0.282 - 0.285$ | $\text{lb/in}^3$ |
   | **Young's Modulus** | $29.7 - 30.9$ | $10^6\text{ psi}$ |
   | **Yield Strength (Elastic Limit)** | $112 - 136$ | $\text{ksi}$ |
   | **Tensile Strength** | $125 - 154$ | $\text{ksi}$ |
   | **Elongation** | $15 - 23$ | $\%$ strain |
   | **Poisson's Ratio** | $0.285 - 0.295$ | — |
   | **Fatigue Strength ($10^7$ cycles)** | $56 - 65$ | $\text{ksi}$ |

   > The material selected is **low alloy steel, AISI 4340, oil quenched and tempered at $650^\circ\text{C}$** for its ideal mechanical properties and low cost. This steel maintains a density typical of other forms of steel while exhibiting a high Young's modulus, strong yield/tensile strength, and reliable fatigue resistance.

3. **Boundary Conditions & Loading**
   ![Boundary Conditions](path/to/boundary_conditions.png)
   > As shown in the setup, the beam is modeled as a solid body with **Fixed Supports** on the four sides of the square driver (`A`). A force of **27.3 lbf** *(Note: figure label shows `37.5 lbf`)* is applied in the $-Z$ direction on the opposite end face (`B`) to generate a **$600\text{ in}\cdot\text{lbf}$** counterclockwise moment about the driver.

4. **Updated Stress Results** *(To be completed)*
5. **Updated Deformation Results** *(To be completed)*
6. **Updated Safety Factors & Cost Comparison** *(To be completed)*

---

### 5.2.2 Engineering Reflection

**1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?**
> I would primarily consider the marketing and usability of this product. When selling goods, it is important to differentiate between competitors' offerings, which is where direct marketing comes into play. I would focus on making my product appear more usable than others, such as by adding ergonomically shaped rubber grips or offering it in multiple colors that appeal to a wide variety of consumers. I would also consider the packaging I would sell my torque wrench in, ensuring that it lists the technical specifications at a quick glance and can be conveniently recycled.

**2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?**
> It would be very important to know who is supplying the metal the torque wrench is made of, and whether their process ensures uniform specifications across wrenches made with different batches of metal. If a supplier is unable to meet our standards, we would have to increase our factors of safety to account for differences in metal quality, or choose a different metal that can be manufactured consistently well. It may be worth working with a more expensive supplier if it means fewer recalls or unusable parts, which would in turn affect the unit cost of the wrench.
>
> This plays hand-in-hand with having an understanding of business principles, including economics, accounting, and finance. A product is only as good as the company behind it, so it is valuable for engineers to keep the needs of a business in mind so that it can continue to function in the future.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**
> I would speak to those who use torque wrenches the most in order to learn the features they wish their current wrenches had. By speaking with construction workers, engineers, and trade workers, I would learn what can make our product stand out directly from those who would be purchasing our product. I would also consider speaking to retailers that sell torque wrenches—such as Home Depot and Lowe's—in order to collect raw statistics on purchasing trends and identify what features popular products share. This approach can be applied to any product and target market, ranging from consumer goods to digital services.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**
> Both technology and the social landscape change rapidly, and engineers sit at the intersection of these two overarching fields. Engineers harness current technologies to create products that solve problems, and these problems evolve from one year to the next (for example, the rapid advancement of AI tools and data centers). It is paramount that engineers face these challenges with an open mind, utilizing modern resources to meet current public sentiment. This can be achieved through passive learning, such as reading news articles and technical publications, or active learning, such as engaging with consumers and suppliers. Engineers need to be adaptable, understanding, and savvy in order to create impactful solutions that meet the needs of customers.

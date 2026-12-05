---
layout: default
title: "MAE 3270: Final Homework on Torque Wrench Design"
---

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  }
};
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# MAE 3270: Final Homework on Torque Wrench Design
_______
# 5.1

## 5.1.1

### 1)

$$P = \frac{M}{L} = \frac{600\text{ in}\cdot\text{lbf}}{16\text{ in}} = 37.5\text{ lbf}$$

$$I = \frac{bh^3}{12} = \frac{(0.50\text{ in})(0.45\text{ in})^3}{12} = 3.80 \times 10^{-3}\text{ in}^4$$

$$c = \frac{h}{2} = \frac{0.45\text{ in}}{2} = 0.225\text{ in}$$

Max normal bending stress:

$$\sigma_{\max} = \frac{Mc}{I} = \frac{6M}{bh^2} = \frac{6(600\text{ in-lbf})}{(0.50\text{ in})(0.45\text{ in})^2} = 35.56\text{ ksi}$$

Load point deflection:

$$\delta = \frac{PL^3}{3EI} = \frac{4ML^2}{Ebh^3} = \frac{4(600\text{ in-lbf})(16\text{ in})^2}{(32 \times 10^6\text{ psi})(0.50\text{ in})(0.45\text{ in})^3} = 0.421\text{ in} < 1\text{ in} \quad (\text{fails})$$

Static Strength Safety Factor:

$$X_o = \frac{S_u}{\sigma_{\max}} = \frac{370\text{ ksi}}{35.556\text{ ksi}} = 10.4 \ge 2.0 \quad (\text{Passes})$$

Crack Growth Safety Factor:

$$K_I = Y\sigma_{\max}\sqrt{\pi a} = (1.12)(35.556\text{ ksi})\sqrt{\pi(0.04\text{ in})} = 14.117\text{ ksi}\sqrt{\text{in}}$$

$$X_K = \frac{K_{IC}}{K_I} = \frac{15\text{ ksi}\sqrt{\text{in}}}{14.117\text{ ksi}\sqrt{\text{in}}} = 1.06 < 2.0 \quad (\text{fails})$$

Fatigue stress safety factor:

$$X_S = \frac{S_f}{\sigma_a} = \frac{150\text{ ksi}}{35.556\text{ ksi}} = 4.22 \ge 1.5 \quad (\text{Passes})$$

Weight: (Assumed to be a perfect rectangle):

$$V = L \cdot b \cdot h = (16\text{ in})(0.50\text{ in})(0.45\text{ in}) = 3.60\text{ in}^3$$

$$W = \rho V = (0.29\text{ lb/in}^3)(3.60\text{ in}^3) = 1.04\text{ lb}$$

Price:

$$(\$)(W) = (\$6.00/\text{lb})(1.04\text{ lb}) = \$6.26$$

<img src="../../assets/images/3270/Screenshot 2026-12-04 194855.png" width=800px>

### 2)

<img src="../../assets/images/3270/Screenshot 2026-12-04 194904.png" width=800px>
<img src="../../assets/images/3270/Screenshot 2026-12-04 194912.png" width=800px>

---

## 5.1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

The maximum normal stress for the FEM was 35.51 ksi at the portion of the rod near the fixed drive, though the max for the entire wrench was 96.16 ksi. This is because while the max normal stress from the hand calculations assumes that the bar is fixed on its surface at the point where the center of the drive is, whereas the FEA offsets the fixed portion to be the walls of the drive. This induces a stress at the contact point between the drive and the bar that did not exist for the hand calculations, yet is the maximum stress of the system. If we only analyze the bar itself, we can see how probing the bar at roughly length L from the end of the applied force yields a stress (35.51 ksi) very similar to what was calculated, (35.56 ksi), representing a 0.14% difference between the values.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The displacement calculated was 0.421 inches, while the FEM displacement was 0.467 inches. This represents a difference of approximately 10.3%. This is a relatively large difference which can again be due to the difference to how the driver of the wrench was constrained. By setting the driver's walls as fixed rather than the point on the beam where the driver is located, the FEM also factors in torsion in the lower 0.1 in of the driver, enhancing the displacement in this portion of the beam and therefore the load point as well.

---

# 5.2

## 5.2.1

### 1)

<img src="../../assets/images/3270/Screenshot 2026-12-04 194924.png" width=800px>
<img src="../../assets/images/3270/Screenshot 2026-12-04 194934.png" width=800px>
<img src="../../assets/images/3270/Screenshot 2026-12-04 194943.png" width=800px>
<img src="../../assets/images/3270/Screenshot 2026-12-04 194954.png" width=800px>

To satisfy the 1.00 in minimum deflection requirement while keeping peak bending stresses below the yield, fatigue, and fracture limits of AISI 4340, the overall bar length was extended from 16.00 in to 22.00 in, (though with a 21.75 in moment arm due to an offsetting fillet behind the drive) and the bending-plane thickness was reduced from 0.45 in to 0.42 in, since deflection scales with $L^2/h^3$ while bending stress scales with $1/h^2$. Meanwhile, I increased the bar width from 0.50 in to 0.54 in in order to offset the increase in stress due to the thinner profile while keeping the bar's max bending stress at 70.68 ksi. I also added 0.05 in and 0.06 in fillets at the base of the drive to mitigate the sharp geometric stress concentration present in the baseline model. This works to reduce the maximum stress of the wrench from 96.16 ksi to 80.92 ksi.

---

### 2)

**Low alloy steel, AISI 4340, oil quenched & tempered at $425^{\circ}\text{C}$**

| Property | Range | Units |
| :--- | :--- | :--- |
| Density | 0.282 – 0.285 | $\text{lb/in}^3$ |
| Young's modulus | 29.7 – 30.9 | $10^6\text{ psi}$ |
| Specific stiffness | $8.73 \times 10^6$ – $9.1 \times 10^6$ | $\text{lbf}\cdot\text{ft/lb}$ |
| Yield strength (elastic limit) | 178 – 218 | $\text{ksi}$ |
| Tensile strength | 191 – 235 | $\text{ksi}$ |
| Specific strength | $5.25 \times 10^4$ – $6.39 \times 10^4$ | $\text{lbf}\cdot\text{ft/lb}$ |
| Elongation | 8 – 12 | $\%$ strain |
| Tangent modulus | 345 | $\text{ksi}$ |
| Compressive strength | 178 – 218 | $\text{ksi}$ |
| Flexural modulus | 29.7 – 30.9 | $10^6\text{ psi}$ |
| Flexural strength (modulus of rupture) | 178 – 218 | $\text{ksi}$ |
| Shear modulus | 11.5 – 12 | $10^6\text{ psi}$ |
| Bulk modulus | 22.9 – 25.2 | $10^6\text{ psi}$ |
| Poisson's ratio | 0.285 – 0.295 | |
| Shape factor | 17 | |
| Hardness - Vickers | 385 – 475 | $\text{HV}$ |
| Elastic stored energy (springs) | 44.1 – 64.5 | $\text{ft}\cdot\text{lbf/in}^3$ |
| Fatigue strength at $10^7$ cycles | 75.3 – 87 | $\text{ksi}$ |
| Fatigue strength model (stress amplitude) | 65.8 – 99.5 | $\text{ksi}$ |

<img src="../../assets/images/3270/Screenshot 2026-12-04 185323.png" width=800px>

The material I selected for my wrench is low-alloy steel, AISI 4340, oil quenched and tempered at $425^{\circ}\text{C}$ for its ideal mechanical properties and low cost. This steel is able to balance a density typical of other steels at $\rho = 0.2835\text{ lbm/in}^3$ while having a high Young's modulus of roughly $E = 30.3\text{ Msi}$. The quench and high-temperature tempering contribute to these favorable mechanical properties and allow for a relatively small cross sectional area.

---

### 3)

<img src="../../assets/images/3270/Static Struc.png" width=800px>

As you can see, the beam is set as a single object with fixed supports on the four sides of the upper 0.4 in of the driver. A 27.586 lbf applied in the -z direction on the opposite face of the driver, such that it generates a 600 in-lbf counterclockwise moment about the driver's central axis (y).

---

### 4)

<img src="../../assets/images/3270/Stress1.png" width=800px>
<img src="../../assets/images/3270/Stress2.png" width=800px>

---

### 5)

<img src="../../assets/images/3270/Def.png" width=800px>

According to the FEM, the maximum total deformation at the load point is 1.004 in, which exceeds the required minimum deflection of 1.00 in.

Meanwhile, the maximum stress on the wrench occurs at the interface between the driver and the rod, with a maximum of 81 ksi, though the maximum stress on the rod itself is roughly 70.677 ksi. Using the mechanical properties listed for this material in granta, the wrench meets the requirements listed:

- **Load-Point Deflection ($\delta_{\text{FEM}} \ge 1.00\text{ in}$):**
  $$\delta_{\text{FEM}} = 1.004\text{ in} \ge 1.00\text{ in} \quad (\text{Passes})$$
- **Static Strength Safety Factor ($X_o \ge 2.0$):**
  $$X_o = \frac{S_y}{\sigma_{\max}} = \frac{198\text{ ksi}}{70.677\text{ ksi}} = 2.80 \ge 2.0 \quad (\text{Passes})$$
- **Crack Growth Safety Factor ($X_K \ge 2.0$):**
  $$K_I = Y\sigma_{\max}\sqrt{\pi a} = (1.12)(70.677\text{ ksi})\sqrt{\pi(0.04\text{ in})} = 28.07\text{ ksi}\sqrt{\text{in}}$$
  $$X_K = \frac{K_{IC}}{K_I} = \frac{77.35\text{ ksi}\sqrt{\text{in}}}{28.07\text{ ksi}\sqrt{\text{in}}} = 2.76 \ge 2.0 \quad (\text{Passes})$$
- **Fatigue Stress Safety Factor ($X_S \ge 1.5$ at $10^5$ cycles):**
  $$X_S = \frac{S_f}{\sigma_a} = \frac{116\text{ ksi}}{70.677\text{ ksi}} = 1.64 \ge 1.5 \quad (\text{Passes})$$

---

### 6)

- According to Solidworks, the volume of the bar is $7.00\text{ in}^3$. With a density of $0.2835\text{ lb/in}^3$,
  $$W = \rho V = (0.2835\text{ lbm/in}^3)(7.00\text{ in}^3) = 1.98\text{ lbm}.$$
- According to Granta, AISI 4340 low-alloy steel costs approximately <span>$</span>2.00/lbm, meaning that the cost of material for my wrench is $(1.98\text{ lbm}) \times ($<span>$</span>$2.00/\text{lbm})$ or <span>$</span>3.97 per wrench. This is far below the cost of the sample wrench at <span>$</span>6.26.
- This material is fully recyclable with a $40\%$ recycle fraction in current supply.
- As the material selected is AISI 4340, a relatively common steel, it can easily be machined and welded using standard equipment such as CNC mills, drills, and surface grinders.
- This steel has typical metal corrosion resistance properties, meaning that it is rated acceptable in fresh water, weak alkalis, and organic solvents, but is marked as "limited" for salt water and weak acids. It is susceptible to stress corrosion cracking.

<img src="../../assets/images/3270/Screenshot 2026-12-04 185406.png" width=800px>
<img src="../../assets/images/3270/Screenshot 2026-12-04 185433.png" width=800px>

---

## 5.2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

I would primarily consider the marketing of this product. When selling goods, is it important to differentiate between competitors' offerings, which is where direct marketing comes into play. I would focus on making my product appear more usable than others, such as by adding ergonomically-shaped rubber grips or offering it in multiple different colors that appeal to a wide variety of consumers. I would also consider the packaging I would sell my torque wrench in, ensuring that it lists the technical specifications at a quick glance and can be conveniently recyclable.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

It would be very important to know who is supplying the metal the torque wrench is made of, and if their process ensures uniform specifications across wrenches made with different batches of metal. If a supplier was unable to meet our standards, then we would have to increase our factors of safety in order to account for differences in metal quality, or choose a different metal that can be manufactured consistently well. It may be worth working with a more expensive supplier if it means fewer recalls or unusable parts, which would in turn drive up the cost of the wrench.

This plays hand-in-hand with having an understanding of business principles, including economics, accounting, and finance. A product is only as good as the company behind it, so it is valuable for engineers to keep the needs of a business in mind so that it can continue to function in the future.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

I would speak to those who use torque wrenches the most in order to learn the features they wish their current wrenches have. By speaking with construction workers, engineers, and trade workers, I would learn what can make our product stand out directly from those who would be purchasing our product. While I am unsure if this is common, I would also consider speaking to retailers that sell torque wrenches such as Home Depot and Lowes in order to collect raw statistics on purchasing trends and what features popular products have.

This can be applied to any product and any target market/audience, ranging from consumer goods to digital services.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Both technology and the social landscape change rapidly, and engineers sit at their intersection of these two overarching fields. Engineers harness current technologies in order to create products that solve a problem, and these problems may change from one year to the next (consider the rapid advancement of AI tools and data centers). It is paramount that engineers face these challenges with an open mind, utilizing modern resources to meet current public sentiment. This can be achieved through passive learning, such as by reading news articles and publications, or active learning, such as by engaging with consumers and suppliers. Engineers need to be adaptable, understanding, and savvy in order to create impactful solutions that meet the needs of customers.

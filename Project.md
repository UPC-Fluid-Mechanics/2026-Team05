
# Design of an Axial Fan for a Car Radiator – Team 5

## 1. Introduction

The objective of this project is to design an axial fan for a car radiator and to evaluate its performance using CFD. The work is organised in three parts: preliminary design (mean-line sizing), detailed design of the blades, and numerical validation of the resulting geometry.

### 1.1 Reference designs

- Ambdekar et al. (2014), *Design and Analysis of Engine Cooling Fan* – [201314DesignandAnalysisofEngineCoolingFan-Tushar.pdf](References/201314DesignandAnalysisofEngineCoolingFan-Tushar.pdf)
- Elhaj et al. (2024), *CFD Modeling of a Radiator Axial Fan for Air Flow* – [CFD_MODELING_OF_A_RADIATOR_AXIAL_FAN_FOR_AIR_FLOW_.pdf](References/CFD_MODELING_OF_A_RADIATOR_AXIAL_FAN_FOR_AIR_FLOW_.pdf)
- Pereira et al. (2021), *Improved Aerodynamics of a Hollow-Blade Axial Flow* – [Improved_Aerodynamics_of_a_Hollow-Blade_Axial_Flow-1.pdf](References/Improved_Aerodynamics_of_a_Hollow-Blade_Axial_Flow-1.pdf)
- SPAL VA18-AP71/LL-59A, Commercial 12 V automotive axial fan - [VA18-AP71-LL-59A-42S.pdf](References/VA18-AP71-LL-59A-42S.pdf)
- Domo PA66 technical information - [Domo_PA66_TECHNYL_A_218_V30_BK_34NG.pdf](References/Domo_PA66_TECHNYL_A_218_V30_BK_34NG.pdf)

### 1.2 Target specifications

The SPAL VA18-AP71/LL-59A is used as a commercial benchmark. Its external dimensions and performance curve provide a reference, while the blade geometry will be independently designed.
The preliminary design ranges below are based on the literature. 

| Parameter | Target range / value | Source |
|-----------|---------------------|--------|
| Flow rate $Q$ | 0.5 – 2.5 m³/s | Literature review |
| Pressure rise $\Delta p$ | 100 Pa | Literature review |
| Rotational speed $N$ | 1500 – 2500 rpm | Literature review |
| Tip diameter $D$ | 385 mm | SPAL reference |
| Hub diameter $D_h$ | Approximately 128 mm | SPAL reference |
| Power supply | 12 V DC | SPAL reference |

The SPAL performance curve provides the following reference operating points in suction configuration:

| Flow rate $Q$ (m³/h) | Flow rate $Q$ (m³/s) | Static pressure $\Delta p_s$ (Pa) |
|---------------------:|---------------------:|----------------------------------:|
| 3090 | 0.858 | 49.0 |
| 2840 | 0.789 | 73.5 |
| 2510 | 0.697 | 98.1 |
| 2170 | 0.603 | 122.6 |

The selected nominal operating point is approximately 2840 m³/h (0.789 m³/s) at 73.5 Pa static pressure.

## 2. Design

### 2.1 Specification and dimensionless parameters

### Assumptions

The following values are preliminary design assumptions. Some are taken from the SPAL reference, while others are based on standard engineering assumptions.

| Symbol | Value | Meaning | Source |
|--------|-------|---------|--------|
| $\rho$ | 1.2 kg/m³ | Air density (approximately 20 °C) | Engineering assumption |
| $\mu$ | $1.81\times10^{-5}$ Pa·s | Dynamic viscosity | Engineering assumption |
| $D$ | 0.385 m | Tip diameter | SPAL reference |
| $D_h$ | 0.128 m | Hub diameter | SPAL reference |
| $\nu = D_h/D$ | 0.332 | Hub-to-tip diameter ratio | Calculated from SPAL dimensions |
| $N$ | 1500 rpm | Preliminary rotational speed | Literature range; selected design value |
| $\eta$ | 1 | Ideal efficiency for the first theoretical estimate | Ideal assumption |
| $Q$ | 0.789 m³/s | Selected nominal flow rate | SPAL performance curve |
| $\Delta p_s$ | 73.5 Pa | Static pressure at the nominal operating point | SPAL performance curve |
| $\Delta p_0$ | 100 Pa | Preliminary pressure rise | Total pressure rise required for the mean-line analysis | To be established |


### Method

1. Angular speed:

   $$\omega = \frac{2\pi N}{60}$$

2. Annulus area and axial velocity:

   $$A = \frac{\pi}{4}\left(D^2-D_h^2\right), \qquad c_x = \frac{Q}{A}$$

3. Mean radius and blade speed:

   $$r_m = \sqrt{\frac{r_h^2+r_t^2}{2}}, \qquad U_m = \omega r_m$$

4. Euler equation, assuming axial inlet flow ($c_{\theta 1}=0$):

   $$\Delta p_0 = \rho U_m(c_{\theta 2}-c_{\theta 1})$$

5. Flow angles at the mean radius:

   $$\tan\beta_1 = \frac{U_m}{c_x}, \qquad \tan\beta_2 = \frac{U_m-c_{\theta 2}}{c_x}$$

6. Relative velocity calculations:

   $$W_1 = \sqrt{c_x^2 + (U_m-c_{\theta 1})^2}$$

   $$W_2 = \sqrt{c_x^2 + (U_m-c_{\theta 2})^2}$$

7. Dimensionless flow and pressure coefficients:

   $$\phi = \frac{Q}{\omega D^3}, \qquad \psi = \frac{\Delta p_0}{\rho\omega^2D^2}$$

8. Power estimation:

   $$P_{\mathrm{air}} = Q\Delta p_0, \qquad P_{\mathrm{shaft}} = \frac{P_{\mathrm{air}}}{\eta}$$


### Preliminary results

For the selected nominal flow rate, using the SPAL reference dimensions and a rotational speed of 1500 rpm:

| Quantity | Preliminary result |
|----------|-------------------|
| Annulus area $A$ | 0.10355 m² |
| Angular speed $\omega$ | 157.08 rad/s |
| Axial velocity $c_x$ | 7.62 m/s |
| Mean radius $r_m$ | 0.1434 m |
| Blade speed $U_m$ (mean) | 22.53 m/s |
| Blade speed $U_{\mathrm{tip}}$ | 30.24 m/s |
| Inlet relative velocity $W_1$ | 23.79 m/s |
| Outlet relative velocity $W_2$ | 20.32 m/s |
| Flow coefficient $\phi$ | 0.0880 |
| Pressure coefficient $\psi$ | 0.0228 |
| Pressure power $Q\Delta p$ | 78.9 W |

### Dimensionless performance coefficients
![diagramme_phi_psi.png](images/diagramme_phi_psi.png)

The dimensionless flow coefficient ($\phi$) and pressure coefficient ($\psi$) are used to characterize the operating range of different turbomachines. This operating point lies within the axial fan region of the diagram. This confirms that the selected design parameters are consistent with the expected operating range of an axial fan.


### 2.2 Geometry description of all parts of the axial fan
| Geometry | Preliminary result |
|----------|-------------------|
| Tip diameter $D$ | 0.385 m |
| Hub diameter $D_h$ | 0.128 m |
| Number of blades | 8 |
| Inlet relative angle $\beta_1$ | 71.32 deg |
| Outlet relative angle $\beta_2$ | 67.97 deg |

The axial fan geometry is based on the dimensions of the commercial SPAL VA18-AP71/LL-59A fan.
The fan has an external diameter of 385 mm and a hub diameter of approximately 128 mm.
The preliminary design has eight blades distributed uniformly around the hub.
The blade inlet and outlet angles are determined from the preliminary velocity triangle analysis at the mean radius. 

### 2.3 Materials and characteristics

The fan blades can be made of PA66-GF30 (30% glass fibre reinforced polyamide 66). This material is commonly used in automotive applications, including cooling fans. It offers good mechanical strength, stiffness and thermal resistance, making it suitable for the operating conditions of an automotive radiator fan.
The material is chsoen according to the technical information provided by [DOMO Chemicals – TECHNYL](https://www.domochemicals.com/).

### 2.4 Mean line analysis


### Theoretical Background & Methodology

In the initial design phase, the complex 3D unsteady flow through the axial car radiator fan rotor is simplified via a cylindrical cut at the **mean radius** ($r_m = 0.1434\ \text{m}$, $Z = 8$ blades) unwrapped into a **2D cascade** of airfoils spaced by pitch $t$ (denoted $s$ in Dixon), using relative flow angles ($\beta_1 = 71.32^\circ$, $\beta_2 = 67.97^\circ$) and velocities:

- **Diffusion Factor & Cascade Geometry**: To limit suction-side deceleration and avoid boundary-layer separation (stall), the diffusion factor is constrained:
  
 $$DF = \left(1 - \frac{\cos\beta_1}{\cos\beta_2}\right) + \frac{1}{2}\frac{t}{l}\cos\beta_1\left(\tan\beta_1 - \tan\beta_2\right)$$
 
  From a target $DF_{\text{obj}}$, we derive : 
  The maximum pitch-to-chord ratio $$t/l$$, 
  the solidity $\sigma = 1/(t/l)$,
  the pitch $t = 2\pi r_m / Z$,
  and the minimum chord $l = t / (t/l)$.
  
- **Lift Coefficient ($C_L$)**: Ideal lift ($C_D = 0$) is $C_{L,\text{id}} = 2\,\frac{t}{l}\,\cos\beta_\infty(\tan\beta_1 - \tan\beta_2)$, and viscous-corrected lift ($C_D \approx 0.02$) is $C_L = C_{L,\text{id}} - C_D\tan\beta_\infty$, aiming around $C_L \approx 1.0$.

- **Howell's Correlation & Blade Angles**: With zero incidence ($i = 0 \Rightarrow \beta'_1 = \beta_1$), deflection $\varepsilon = \beta_1 - \beta_2$, circular camber line ($a/l = 0.5$), and $n = 0.5$ for a fan cascade:
  $$m = 0.23\left(\frac{2a}{l}\right)^2 + \frac{\beta_2}{500}, \qquad \theta = \frac{\varepsilon}{1 - m(t/l)^n}, \qquad \delta = m\theta(t/l)^n$$
  With sign-corrected outlet blade angle $\beta'_2 = \beta_2 - \delta$ and stagger angle $\xi = \frac{1}{2}(\beta'_1 + \beta'_2)$.

---

### Comparison of Two Approaches ($DF_{\text{obj}} = 0.4$ vs. $DF_{\text{obj}} = 0.5$)

For $\beta_1 = 71.32^\circ$, $\beta_2 = 67.97^\circ$, $r_m = 0.1434\ \text{m}$, $Z = 8$ ($t = 112.63\ \text{mm}$, $\beta_\infty = 69.78^\circ$, $\tan\beta_\infty = 2.7145$), and $C_D = 0.02$:

| Parameter | Symbol | Approach 1: $DF_{\text{obj}} = 0.4$ (Selected) | Approach 2: $DF_{\text{obj}} = 0.5$ |
| :--- | :---: | :---: | :---: |
| Pitch-to-chord ratio | $t/l$ | **$3.259$** | $4.545$ |
| Solidity | $\sigma$ | **$0.307$** | $0.220$ |
| Minimum chord length | $l_{\min}$ | **$34.56\ \text{mm}$** | $24.78\ \text{mm}$ |
| Ideal lift coefficient | $C_{L,\text{id}}$ | **$1.096$** | $1.528$ |
| Design lift coefficient | $C_L$ | **$1.042$** | $1.474$ |
| Camber angle (Howell) | $\theta$ | **$9.87^\circ$** | $11.55^\circ$ |
| Deviation angle (Howell) | $\delta$ | **$6.52^\circ$** | $8.20^\circ$ |
| Outlet blade angle | $\beta'_2$ | **$61.45^\circ$** | $59.77^\circ$ |
| Stagger angle | $\xi$ | **$66.38^\circ$** | $65.55^\circ$ |

---

### Critical Assessment & Limitations

- **Choice of $DF_{\text{obj}} = 0.4$ over $0.5$**: Setting $DF_{\text{obj}} = 0.5$ pushes $C_L$ up to **$1.474$** (well above the recommended $C_L \approx 1.0$ threshold, risking high aerodynamic loading and stall) and gives a very thin chord ($24.78\ \text{mm}$) with an even higher $t/l \approx 4.55$. Lowering the target to **$DF_{\text{obj}} = 0.4$** brings $C_L$ right near **$1.042$** and provides a more realistic minimum chord of **$34.56\ \text{mm}$** for a compact car radiator fan.
  
- **Design Trade-Offs**: Lowering $DF_{\text{obj}}$ reduces $t/l$ (increases solidity $\sigma$) and lowers separation risk, but increases required blade chord/area, wetted-surface friction losses, mass, and packaging constraints. Conversely, raising $DF_{\text{obj}}$ reduces chord size at the cost of higher loading and stall risk.
- **Sign Correction on Outlet Angle**: The outlet blade angle formula was corrected to $\beta'_2 = \beta_2 - \delta$ (yielding $\beta'_2 = 61.45^\circ$ and $\xi = 66.38^\circ$ for $DF_{\text{obj}} = 0.4$) so the blade curvature aligns physically with the flow deflection ($\beta_1 > \beta_2$).
  
- **Howell's Correlation Limitation ($t/l \approx 3.26 > 1.5$)**: Howell's correlation was empirically fitted for pitch-to-chord ratios roughly in the **$0.5\text{–}1.5$** range. At **$t/l \approx 3.26$** (and even more at $4.55$), the cascade operates well outside its calibrated range with low solidity and widely spaced blades; therefore, the estimated deviation angle ($\delta$) and derived angles ($\theta$, $\beta'_2$, $\xi$) are **very uncertain** and should be cross-checked with isolated-airfoil theory or CFD.


### D3 — Radial Equilibrium Design (Free Vortex Analysis)

#### 1. Theoretical Framework (Adapted from Lewis, *RE-DES*)
In the inverse radial equilibrium formulation for a rotor, the axial velocity profile $c_x(r)$ is obtained from the prescribed swirl distribution $c_\theta(r)$:

$$\frac{\mathrm{d}}{\mathrm{d}r}\,c_x(r)^2 = 2\left(\omega - \frac{c_\theta(r)}{r}\right)\frac{\mathrm{d}(r c_\theta(r))}{\mathrm{d}r}$$

$$c_x(r) = \sqrt{f(r) + k}, \qquad f(r) = 2\int_{r_h}^{r}\left(\omega - \frac{c_\theta(r)}{r}\right)\mathrm{d}(r c_\theta(r))$$

Under a **free vortex** law ($c_\theta r = B = c_{\theta,\mathrm{rms}} r_{\mathrm{rms}}$), the radial integral term $f(r)$ stays flat along the span, so the axial velocity remains uniform. Solidity $\sigma$ and lift coefficient $C_L$ are then computed along the blade from the diffusion factor constraint ($DF < 0.6$) and drag assumption:

$$\sigma = \frac{\cos\beta_1(\tan\beta_1 - \tan\beta_2)}{2\,DF - 2\left[1 - \frac{\cos\beta_1}{\cos\beta_2}\right]}, \qquad C_L = \frac{2\cos\beta_m(\tan\beta_1 - \tan\beta_2)}{\sigma} - C_D\tan\beta_m$$

- **Initial vs. refined $k$**: The first estimate $k = c_{x,\mathrm{rms}}^2 - f(r_{\mathrm{rms}})$ already gives $58.0595\ \text{m}^2/\text{s}^2$, and `brentq` root-finding on $Q_{\mathrm{data}} - Q(k) = 0$ confirms the same constant to match $Q = 0.789\ \text{m}^3/\text{s}$.

---

#### 2. Operating Point & Global Results
- **Geometry & kinematics**: $r_h = 0.064\ \text{m}$, $r_t = 0.1925\ \text{m}$ ($h = 0.3325$), $r_{\mathrm{rms}} = 0.1434\ \text{m}$, $Z = 8$, $\omega = 1500\ \text{rpm}$, $c_{\theta,\mathrm{rms}} = 3.6984\ \text{m/s}$, $c_{x,\mathrm{rms}} = 7.6197\ \text{m/s}$.
- **Swirl law**: Free vortex with $B = 0.5305\ \text{m}^2/\text{s}$ and $k = 58.0595\ \text{m}^2/\text{s}^2$.
- **Flow & pressure performance**:
  - $Q = 0.789\ \text{m}^3/\text{s}$ (`error = 0.0e+00 %`)
  - $\Delta p_{0,\mathrm{avg}} = 100.00\ \text{Pa}$ (Euler)
  - $\Delta p_{0,\mathrm{avg,net}} = 93.48\ \text{Pa}$ (`error = 6.5e+00 %` vs. $100\ \text{Pa}$ target)
  - $\eta_{\mathrm{avg}} = 93.48\ \%$

---

#### 3. Spanwise Summary (All Stations)

| Station | $r$ (m) | $c_\theta$ (m/s) | $c_x$ (m/s) | $\beta_1$ (deg) | $\beta_2$ (deg) | $\sigma$ | $C_L$ | Chord (mm) | $\Delta p_{0,\mathrm{net}}$ (Pa) | $\eta$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 (Hub) | 0.064 | 8.289 | 7.620 | 52.840 | 13.033 | 16.416 | 0.089 | 825 | 76.826 | 0.768 |
| 1 | 0.078 | 6.777 | 7.620 | 58.214 | 35.914 | 4.649 | 0.225 | 286 | 88.209 | 0.882 |
| 2 | 0.093 | 5.732 | 7.620 | 62.341 | 49.133 | 1.595 | 0.485 | 116 | 93.197 | 0.932 |
| 3 | 0.107 | 4.966 | 7.620 | 65.579 | 57.183 | 0.827 | 0.703 | 69 | 94.459 | 0.945 |
| 4 | 0.121 | 4.380 | 7.620 | 68.173 | 62.510 | 0.520 | 0.867 | 49 | 94.833 | 0.948 |
| 5 (Mid) | 0.135 | 3.918 | 7.620 | 70.288 | 66.288 | 0.363 | 0.989 | 39 | 94.884 | 0.949 |
| 6 | 0.150 | 3.545 | 7.620 | 72.042 | 69.110 | 0.271 | 1.079 | 32 | 94.785 | 0.948 |
| 7 | 0.164 | 3.236 | 7.620 | 73.517 | 71.304 | 0.211 | 1.147 | 27 | 94.605 | 0.946 |
| 8 | 0.178 | 2.977 | 7.620 | 74.774 | 73.061 | 0.170 | 1.199 | 24 | 94.377 | 0.944 |
| 9 (Tip) | 0.193 | 2.756 | 7.620 | 75.856 | 74.503 | 0.140 | 1.239 | 21 | 94.116 | 0.941 |
---

#### 4. Critical Discussion
- **Mass flow & radial equilibrium**: The free vortex law keeps $c_x = 7.620\ \text{m/s}$ uniform and satisfies the target flow rate with zero error (`0.0e+00 %`) and a uniform Euler head of $100.00\ \text{Pa}$.
- **Hub geometry & solidity**: High inner swirl ($c_\theta = 8.289\ \text{m/s}$) and large deflection ($\beta_1 - \beta_2 \approx 39.8^\circ$) produce $\sigma = 16.416$ and a chord of $825\ \text{mm}$ at the hub, which is impractical for packaging and blade spacing.
- **Spanwise loading & net pressure**: Lift is strongly skewed from $C_L = 0.089$ at the hub to $C_L = 1.239$ at the tip (increasing tip stall and noise risk), while viscous losses pull the average net pressure rise down to $93.48\ \text{Pa}$, so reaching $100\ \text{Pa}$ net requires iterating on the target Euler pressure rise (or $B$).


### Reference Notebook Comparison & Direct Verification (Free Vortex)

#### 1. Theoretical Reference Notebook (D3 — Lewis *RE-DES* Baseline)
The professor's reference notebook (`D3_RadialEquilibriumDesign.ipynb`) implements the same inverse radial equilibrium framework—solving $c_x(r) = \sqrt{f(r) + k}$ with $f(r) = 2\int_{r_h}^{r}(\omega - c_\theta/r)\,\mathrm{d}(rc_\theta)$ and refining $k$ via `brentq` on $Q_{\text{data}} - Q(k) = 0$—but is configured on a smaller baseline operating point:

- **Reference geometry & operating point**: $D_h = 0.064\ \text{m}$ ($r_h = 0.032\ \text{m}$), $D_t = 0.25\ \text{m}$ ($r_t = 0.125\ \text{m}$, $h = 0.2560$), $r_{\text{rms}} = 0.0912\ \text{m}$, $Z = 5$ blades, $Q_{\text{data}} = 1716/3600 = 0.4767\ \text{m}^3/\text{s}$, $\omega = 2275\ \text{rpm}$, $\Delta p_{0,\text{target}} = 70\ \text{Pa}$.
- **Reference design assumptions**: Uses $DF_{\text{target}} = 0.3$ and $C_D = 0.05$ in the baseline cells, and includes a `table` option with example `c_theta_array` values tied to that reference grid rather than the radiator fan.
- **Role in this project**: Used as a methodological and numerical benchmark (verifying the `brentq` mass-flow constraint and the inverse-to-direct workflow) before evaluating the car radiator fan operating point ($Q = 0.789\ \text{m}^3/\text{s}$, $\omega = 1500\ \text{rpm}$, $\Delta p_{0,\text{target}} = 100\ \text{Pa}$, $Z = 8$, $h = 0.3325$).

---

#### 2. Direct Radial Equilibrium Verification on the Radiator Fan
To verify that the inverse free-vortex rotor geometry is self-consistent, the spanwise outlet angles $\beta_2(r)$ from the inverse run were fed into the iterative direct radial equilibrium solver ($m = 600$, under-relaxation on $L(r)$, $(K_1, K_2)$ convergence tolerance $10^{-6}$):

- **Convergence**: Reached in **15 iterations** ($K_1 = 7.619752$, $K_2 = 7.619748$, final error `9.05e-05 %`).
- **Global closure**:
  - Flow rate: $Q_{\text{calc}} = 2840.4\ \text{m}^3/\text{h}$ ($0.789\ \text{m}^3/\text{s}$, error `6.98e-05 %` vs. target).
  - Area-weighted Euler pressure rise: $\Delta p_{0,\text{avg}} = 100.00\ \text{Pa}$ (error `0.00 %` vs. target).

| Station | $r$ (m) | $c_x$ (m/s) | $c_\theta$ (m/s) | $\beta_1$ (deg) | $\beta_2$ (deg) | Local $\Delta p_0$ (Pa) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0.064 | 7.620 | 8.289 | 52.840 | 13.033 | 100.000 |
| 1 | 0.078 | 7.620 | 6.777 | 58.214 | 35.914 | 100.000 |
| 2 | 0.093 | 7.620 | 5.732 | 62.340 | 49.133 | 99.998 |
| 3 | 0.107 | 7.620 | 4.966 | 65.579 | 57.183 | 99.996 |
| 4 | 0.121 | 7.620 | 4.380 | 68.172 | 62.510 | 99.998 |
| 5 | 0.135 | 7.620 | 3.918 | 70.288 | 66.288 | 99.997 |
| 6 | 0.150 | 7.620 | 3.545 | 72.042 | 69.110 | 99.998 |
| 7 | 0.164 | 7.620 | 3.236 | 73.517 | 71.304 | 99.996 |
| 8 | 0.178 | 7.620 | 2.977 | 74.774 | 73.061 | 99.997 |
| 9 | 0.193 | 7.620 | 2.756 | 75.856 | 74.503 | 99.998 |

---
### Reference Notebook Comparison & Direct Verification (Free Vortex)

#### 1. Theoretical Reference Notebook (D3 — Lewis *RE-DES* Baseline)
The professor's reference notebook (`D3_RadialEquilibriumDesign.ipynb`) implements the same inverse radial equilibrium framework—solving $c_x(r) = \sqrt{f(r) + k}$ with $f(r) = 2\int_{r_h}^{r}(\omega - c_\theta/r)\,\mathrm{d}(rc_\theta)$ and refining $k$ via `brentq` on $Q_{\text{data}} - Q(k) = 0$—but is configured on a smaller baseline operating point:

- **Reference geometry & operating point**: $D_h = 0.064\ \text{m}$ ($r_h = 0.032\ \text{m}$), $D_t = 0.25\ \text{m}$ ($r_t = 0.125\ \text{m}$, $h = 0.2560$), $r_{\text{rms}} = 0.0912\ \text{m}$, $Z = 5$ blades, $Q_{\text{data}} = 1716/3600 = 0.4767\ \text{m}^3/\text{s}$, $\omega = 2275\ \text{rpm}$, $\Delta p_{0,\text{target}} = 70\ \text{Pa}$.
- **Reference design assumptions**: Uses $DF_{\text{target}} = 0.3$ and $C_D = 0.05$ in the baseline cells, and includes a `table` option with example `c_theta_array` values tied to that reference grid rather than the radiator fan.
- **Role in this project**: Used as a methodological and numerical benchmark (verifying the `brentq` mass-flow constraint and the inverse-to-direct workflow) before evaluating the car radiator fan operating point ($Q = 0.789\ \text{m}^3/\text{s}$, $\omega = 1500\ \text{rpm}$, $\Delta p_{0,\text{target}} = 100\ \text{Pa}$, $Z = 8$, $h = 0.3325$).

---

#### 2. Direct Radial Equilibrium Verification on the Radiator Fan
To verify that the inverse free-vortex rotor geometry is self-consistent, the spanwise outlet angles $\beta_2(r)$ from the inverse run were fed into the iterative direct radial equilibrium solver ($m = 600$, under-relaxation on $L(r)$, $(K_1, K_2)$ convergence tolerance $10^{-6}$):

- **Convergence**: Reached in **15 iterations** ($K_1 = 7.619752$, $K_2 = 7.619748$, final error `9.05e-05 %`).
- **Global closure**:
  - Flow rate: $Q_{\text{calc}} = 2840.4\ \text{m}^3/\text{h}$ ($0.789\ \text{m}^3/\text{s}$, error `6.98e-05 %` vs. target).
  - Area-weighted Euler pressure rise: $\Delta p_{0,\text{avg}} = 100.00\ \text{Pa}$ (error `0.00 %` vs. target).

| Station | $r$ (m) | $c_x$ (m/s) | $c_\theta$ (m/s) | $\beta_1$ (deg) | $\beta_2$ (deg) | Local $\Delta p_0$ (Pa) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0.064 | 7.620 | 8.289 | 52.840 | 13.033 | 100.000 |
| 1 | 0.078 | 7.620 | 6.777 | 58.214 | 35.914 | 100.000 |
| 2 | 0.093 | 7.620 | 5.732 | 62.340 | 49.133 | 99.998 |
| 3 | 0.107 | 7.620 | 4.966 | 65.579 | 57.183 | 99.996 |
| 4 | 0.121 | 7.620 | 4.380 | 68.172 | 62.510 | 99.998 |
| 5 | 0.135 | 7.620 | 3.918 | 70.288 | 66.288 | 99.997 |
| 6 | 0.150 | 7.620 | 3.545 | 72.042 | 69.110 | 99.998 |
| 7 | 0.164 | 7.620 | 3.236 | 73.517 | 71.304 | 99.996 |
| 8 | 0.178 | 7.620 | 2.977 | 74.774 | 73.061 | 99.997 |
| 9 | 0.193 | 7.620 | 2.756 | 75.856 | 74.503 | 99.998 |

---

#### 3. Synthesis & Analysis of Your Results
- **Numerical closure is validated**: Both the inverse `brentq` formulation (`0.0e+00 %` flow error) and the direct iterative solver (`6.98e-05 %` flow error, `0.00 %` Euler head error) reproduce the exact same free-vortex kinematics ($c_x \approx 7.620\ \text{m/s}$, $\Delta p_0 \approx 100\ \text{Pa}$).
- **Reference vs. radiator fan scaling**: Compared with the professor's smaller baseline ($h = 0.2560$, $Z = 5$, $\Delta p_0 = 70\ \text{Pa}$), scaling to the radiator fan operating point preserves smooth convergence in the direct check, confirming the implementation is not overfitted to the template parameters.
- **Remaining engineering caveats**: The direct verification only checks inviscid/Euler equilibrium from $\beta_2(r)$; it does not resolve the free-vortex hub geometry limitations (high solidity/chord near $r_h$, tip-skewed $C_L$, and the $93.48\ \text{Pa}$ net pressure rise after $C_D$ losses), which still need geometric/swirl refinement before CAD or CFD.

- 
## 3. CFD

### 3.1 Preliminary airfoil study

![airfoil.png](images/airfoil.png)

A preliminary 2D airfoil model was considered as a first step in the CFD study.
A NACA 65 airfoil was selected for the blade geometry using the Python generation code provided. Unlike the initial NACA 65(1)-212 profile, this approach allows the mean camber to be directly adapted to the aerodynamic parameters obtained from the mean line analysis.
Therefore, the generated blade profile, at the mean radius of the fan, is a NACA 65-C044-12 airfoil. Its chord has been rescaled to 44.3337 mm, corresponding to the chord obtained from the preliminary mean-line analysis. The spanwise dimension of the model is 40 mm.
This preliminary model provides a simplified geometry for mesh refinement. However, an isolated airfoil does not account for the aerodynamic interactions between adjacent blades.
For this reason, the main aerodynamic investigation is carried out using a 2D blade cascade, which better represents the flow through the fan rotor.

### 3.2 2D Cascade simulation

### Mesh description

A Hex-dominant parametric mesh is used in SimScale and the resolution of the bounding box is 100x10x1. 
The background mesh domain is defined as : 
- In the upstream direction : 5 times the chord (0.22 m)
- In the downstream direction : 15 times the chord (0.67 m)
- In the top and bottom directions : from -s/2 to s/2 (56.3 mm)
- In the z direction : airfoil dimension (0.04m)

Three refinement strategies were used to improve the mesh resolution around the airfoil and in the wake region :
- Wake region refinement (Level 2): A refinement box was defined downstream of the airfoil to capture the wake development, velocity gradients and flow separation.
- Surface refinement (Level 4): The airfoil surface was locally refined to improve the representation of its geometry, particularly around the leading and trailing edges.
- Boundary layer refinement: Inflation layers were added along the airfoil surface to capture boundary layer effects. The mesh was configured with 10 layers, an expansion ratio of 1.2 and a thickness parameter of 0.2.

![mesh.png](images/mesh.png)
![meshzoom.png](images/meshzoom.png)

### $y^+$ Estimation

The dimensionless wall distance, $y^+$, is an important parameter for evaluating the quality of the near-wall mesh. It is defined as:

$$
y^+=\frac{u_\tau y_1}{\nu}
$$

where:
- $u_\tau$ is the friction velocity;
- $y_1$ is the distance from the wall to the centre of the first cell;
- $\nu$ is the kinematic viscosity of air.

The friction velocity is defined as:

$$
u_\tau=\sqrt{\frac{\tau_w}{\rho}}
$$

where $\tau_w$ is the wall shear stress and $\rho$ is the air density.

For the present study, the Reynolds number based on the blade chord and the inlet relative velocity is:

$$
Re_l=\frac{\rho W_1 l}{\mu}\approx 6.99\times10^4
$$

The first-layer height was selected to target a $y^+$ value close to 1, which is suitable for a wall-resolved SST $k-\omega$ turbulence model.

The theoretical first-cell-centre distance can be estimated from:

$$
y_1=\frac{y^+\nu}{u_\tau} \approx 0.0115 mm
$$

The actual $y^+$ will be checked from the CFD results, since the wall shear stress varies along the blade surface. 

### Boundary Conditions

The boundary conditions were selected to represent the flow through a blade cascade. The inlet velocity is prescribed using the relative velocity obtained from the preliminary mean-line analysis.
Assuming that the global x-axis corresponds to the axial direction and the y-axis to the tangential direction, the inlet velocity components are:

$$
W_{1x}=W_1\cos(\beta_1)=7.62\ \mathrm{m/s}
$$

$$
W_{1y}=W_1\sin(\beta_1)=22.53\ \mathrm{m/s}
$$

The blade geometry has already been rotated according to the stagger angle. Consequently, the inlet velocity components are still expressed in the global coordinate system and are not rotated again by the stagger angle.
Therofore, air is defined as the working fluid and the flow is considered as incompressible. Boundary conditions are given :

| Boundary | Type | Condition |
|---|---|---|
| Inlet | Velocity inlet | $W_x=7.62$ m/s; $W_y=22.53$ m/s |
| Outlet | Pressure outlet | Static pressure = 0 Pa (gauge) |
| Airfoil | Wall | No-slip condition |
| Upper and lower | Periodic | Periodic condition to simulate the presence of other blades |
| Front and back | symmetry | symmetry |

The SST $k-\omega$ turbulence model was selected for the simulation. This makes it suitable for investigating adverse pressure gradients and possible flow separation around the blade profile.

### Simulation results

#### 1. Velocity and pressure fields

![velocity.png](images/velocity.png)
![staticpressure.png](images/staticpressure.png)

The velocity magnitude field shows an acceleration of the flow around the airfoil, with a velocity deficit in the downstream wake.
The static pressure field shows different pressure levels on the two sides of the airfoil, corresponding to the aerodynamic loading generated by the blade.

To quantify the pressure variation across the cascade, area average monitors were used upstream and downstream of the airfoil. 
The measured average static pressures are:
- Inlet: $p_{s,in}=-23.77\ \mathrm{Pa}$
- Outlet: $p_{s,out}=0\ \mathrm{Pa}$

The static pressure variation is therefore:

$$
\Delta p_s=p_{s,out}-p_{s,in}=-23.77\ \mathrm{Pa}
$$

The same procedure was applied to the total pressure field. The average values obtained are:

- Inlet: $p_{0,in}=317.34\ \mathrm{Pa}$
- Outlet: $p_{0,out}=308.64\ \mathrm{Pa}$

The total pressure variation is:

$$
\Delta p_0=p_{0,out}-p_{0,in}=-8.70\ \mathrm{Pa}
$$

This corresponds to a total pressure decrease. This decrease is consistent with the presence of aerodynamic losses in a stationary cascade.

#### 2. Outlet flow angle

Following the methodology presented in the C3 course notebook, the outlet flow angle $\beta_2$ was determined from the velocity distributions downstream of the airfoil.
A Plot over Path was created approximately $10\ \mathrm{mm}$ downstream of the trailing edge. This distance corresponds to approximately $28\%$ of the airfoil chord.
The axial and tangential velocity components were exported separately from SimScale.

The outlet velocity components were calculated using mass-flow-weighted averages, as implemented in the `compute_bulk_beta2_from_distribution()` function:

$$
\overline{W}_{2x}=
\frac{\int W_{2x}^{2}\,dy}
{\int W_{2x}\,dy}
$$

$$
\overline{W}_{2y}=
\frac{\int W_{2y}W_{2x}\,dy}
{\int W_{2x}\,dy}
$$

The integrals were evaluated numerically using the trapezoidal rule.

The resulting velocity components are:

$$
\overline{W}_{2x}=7.6084\ \mathrm{m/s}
$$

$$
\overline{W}_{2y}=22.4047\ \mathrm{m/s}
$$

The outlet relative flow angle is then obtained from:

$$
\beta_2=
\arctan\left(
\frac{\overline{W}_{2y}}{\overline{W}_{2x}}
\right)
$$

Therefore:

$$
\boxed{\beta_{2,\mathrm{CFD}}=70.43^\circ}
$$

The theoretical inlet and outlet angles obtained from the preliminary mean-line analysis are:

$$
\beta_1=71.32^\circ,
\qquad
\beta_{2,\mathrm{theoretical}}=67.97^\circ
$$

The CFD outlet angle is close to the inlet angle, resulting in a flow deviation of only:

$$
\Delta\beta_{\mathrm{CFD}}
=\beta_1-\beta_{2,\mathrm{CFD}}
\approx 0.88^\circ
$$

This is significantly smaller than the deviation predicted by the preliminary mean-line analysis. The difference suggests that the cascade produces less flow turning than initially expected. This point will be investigated further during the critical analysis of the design.

#### 3. Aerodynamic forces and coefficients

The aerodynamic forces acting on the airfoil were obtained from the SimScale force monitor and exported to a CSV file.

Following the C3 methodology, the mean forces were calculated using the last 200 records of the simulation in order to reduce the influence of the initial transient.

The resulting average force components are:

$$
F_x=-0.102209\ \mathrm{N}
$$

$$
F_y=0.051145\ \mathrm{N}
$$

The mean flow angle is defined according to the Lewis cascade methodology used in the course:

$$
\tan(\beta_m)=
\frac{\tan(\beta_1)+\tan(\beta_2)}{2}
$$

The corresponding mean relative velocity is:

$$
W_m=\frac{c_x}{\cos(\beta_m)}
$$

Using the CFD outlet angle, the calculated values are:

$$
\beta_m\approx70.88^\circ
$$

$$
W_m\approx23.266\ \mathrm{m/s}
$$

The forces are then projected onto the mean flow direction to obtain the lift and drag forces:

$$
L=F_y\cos(\beta_m)-F_x\sin(\beta_m)
$$

$$
D=F_y\sin(\beta_m)+F_x\cos(\beta_m)
$$

The aerodynamic coefficients are calculated using the mean relative dynamic pressure and the reference area $S=lb$:

$$
C_L=\frac{L}{\frac{1}{2}\rho W_m^2lb}=0.19676
$$

$$
C_D=\frac{D}{\frac{1}{2}\rho W_m^2lb}=0.02578
$$



#### 4. Diffusion factor

The diffusion factor was calculated using the Lewis expression implemented in the `compute_cascade_coefficients()` function.

The cascade solidity is defined as:

$$
\sigma=\frac{l}{s}
$$

The diffusion factor is:

$$
DF=
\left(
1-\frac{\cos(\beta_1)}{\cos(\beta_2)}
\right)
+
\frac{0.5}{\sigma}
\cos(\beta_1)
\left[
\tan(\beta_1)-\tan(\beta_2)
\right]
$$

Using the inlet and CFD outlet angles, the calculated diffusion factor is:

$$
\boxed{DF=0.10198}
$$

This value is significantly lower than $0.5$. According to the interpretation provided in the C3 course, this indicates a low level of diffusion and a comfortable operating region, far from the usual diffusion-related stall limit.

However, this low value must also be considered alongside the very small flow deviation obtained from the simulation.

#### 5. Near-wall resolution: $y^+$

The near-wall mesh resolution was assessed using the dimensionless wall distance $y^+$, which is an important parameter for the SST $k-\omega$ turbulence model.

The $y^+$ distribution was extracted from the SimScale post-processor on the selected airfoil surface.

![yplus.png](images/yplus.png)

The statistics obtained are:

| Quantity | Value |
|---|---:|
| Minimum $y^+$ | 0.2404 |
| Average $y^+$ | 1.694 |
| Maximum $y^+$ | 18.79|

The average value is close to the target of $y^+\approx1$, which is appropriate for a wall-resolved SST $k-\omega$ approach.

However, the maximum value reaches approximately $18.79$ near the trailing edge. This indicates that the near-wall resolution is locally less satisfactory in this region, which may be related to the difficulty of generating a suitable mesh around the trailing edge.

Overall, the wall resolution is encouraging, although the local maximum should be considered when interpreting the aerodynamic results. The mesh will be further assessed during the grid convergence study.

#### 6. Mechanical efficiency

The mechanical efficiency of the 2D cascade was estimated following the methodology presented in the C3 course notebook.

The volumetric flow rate was calculated using the axial velocity, blade span and blade pitch:

$$
Q = c_x \ b \ s
$$

The hydraulic power was then obtained from the mean static pressure at the inlet:

$$
P_H = P_{\text{inlet}} \ Q = 0.81599
$$

where $P_{\text{inlet}} = 23.77\ \text{Pa}$ corresponds to the area-averaged static pressure on the inlet boundary.

The mechanical power was calculated using the mean blade peripheral velocity and the tangential force:

$$
P_m = U_m \ F_y = 1.15229 W
$$

Finally, the mechanical efficiency was defined as:

$$
\eta = \frac{P_H}{P_m} = 70.81 %
$$

The efficiency of 70.81% is still preliminary. It uses static pressure difference in absolute value whereas the measured static pressure decreases through the cascade.


### 3.3 Preliminary Design and CFD Assessment

The preliminary mean-line analysis provided the initial aerodynamic parameters required to design the 2D blade cascade. However, the first CFD results reveal significant differences between the theoretical predictions and the numerical results.

| Parameter | Theoretical value | CFD result |
|---|---:|---:|
| Outlet flow angle $\beta_2$ | 67.97° | 70.43° |
| Lift coefficient $C_L$ | Target: 0.80 | 0.197 |
| Drag coefficient $C_D$ | Target: 0.020| $0.02578$ |
| Diffusion factor $DF$ | Target: 0.3440 | 0.10198 |
| Static pressure variation $\Delta p_s$ | -  | $-23.77\ \mathrm{Pa}$ |
| Total pressure variation $\Delta p_0$ | - | $-8.70\ \mathrm{Pa}$ |
| Average $y^+$ | Target: 1.0 | $1.694$ |
| Maximum $y^+$ | - | $18.79$ |

The numerical results indicate that the cascade produces less flow turning than expected. The very low lift coefficient and diffusion factor also suggest that the aerodynamic behaviour of the simulated cascade does not yet match the preliminary design.

These discrepancies may be related to the blade geometry, its orientation or the inlet boundary conditions. Further checks are therefore required to ensure consistency between the theoretical design and the numerical model.

The current results should be considered preliminary. The geometry and simulation setup will be reviewed before proceeding to the radial design and the final 3D rotor geometry.

### 3.4 3D Fan simulation

#### CAD description

The 3D geometry of the axial fan will be designed using the methodology presented in the C4 course session. The CAD model consists of a central hub and eight uniformly distributed blades.
The blade geometry is based on the preliminary parameters obtained in the design part.
The main geometrical dimensions are based on the selected SPAL reference: an external diameter of 385 mm and a hub diameter of 128 mm.

#### Mesh description

The computational domain is discretised using a three-dimensional mesh. It has to be refined near the blade surfaces, leading and trailing edges.
We will use Simscale for the mesh generation. Local mesh refinement is required in regions with strong velocity and pressure gradients to capture the main aerodynamic features of the flow.

#### Boundary conditions

Air is defined as the working fluid. The rotor is modelled using a rotating reference frame (MRF), with a rotational speed of 1500 rpm. The hub, blades and casing are defined as no-slip walls. 
A pressure driven configuration is adopted, with a total pressure inlet of 0 Pa and a static pressure outlet of 0 Pa.
The simulation will be used to analyse the velocity and pressure fields and to evaluate the aerodynamic performance of the designed rotor.

## 4. Experimentation

To characterise and evaluate fan performance in accordance with ISO 5801 and AMCA 210, a set of primary variables must be recorded on the test bench and the corresponding derived quantities computed. These are grouped below into ambient conditions and fluid properties, machine operating quantities, and synthetic indicators and dimensionless parameters.

### 4.1 Relevant Variables of the Axial Fan

*Table 1a. Ambient conditions and fluid properties*

| Quantity | Symbol | Unit | How obtained / Notes |
|---|---|---|---|
| Barometric pressure | $P_a$ | Pa | Measured in the test environment with an absolute barometer |
| Air temperature | $T_a$ | K | Measured at the fan inlet |
| Air density | $\rho$ | kg/m³ | Computed from the ideal-gas equation of state: $\rho = P_a / (R \cdot T_a)$ (1), where $R = 287.05$ J/(kg·K) is the specific gas constant of dry air |
| Dynamic viscosity | $\mu$ | Pa·s | Computed with the linear correlation recommended by ISO 5801:2019 for temperatures between −20 °C and 100 °C: $\mu(T) = (17.1 + 0.048 \cdot T_a) \times 10^{-6}$ (2) |

*Table 1b. Machine operating quantities*

| Quantity | Symbol | Unit | How obtained / Notes |
|---|---|---|---|
| Volumetric flow rate | $Q$ | m³/s | Air flow processed by the machine |
| Mass flow rate | $\dot{m}$ | kg/s | Air flow processed by the machine |
| Static pressure rise | $\Delta p_s$ | Pa | Pressure increase imparted by the fan to the fluid stream |
| Total pressure rise | $\Delta p_0$ | Pa | Pressure increase imparted by the fan to the fluid stream: $\Delta p_0 = \Delta p_s + \tfrac{1}{2}\rho c_2^2$ (3) |
| Rotational speed | $N$ | rpm | Measured on the test bench |
| Angular velocity | $\omega$ | rad/s | $\omega = 2\pi N / 60$ (4) |
| Shaft torque | $M$ | N·m | Resisting torque opposed by the fan rotor |
| Absorbed mechanical power | $P_m$ | W | $P_m = M \cdot \omega$ (5) |

*Table 1c. Synthetic indicators and dimensionless parameters*

| Quantity | Symbol | Unit | Formula | Notes |
|---|---|---|---|---|
| Specific mechanical energy | $Y$ | J/kg | $Y = \Delta p_0 / \rho$ (6) | – |
| Mechanical (overall) efficiency | $\eta$ | – | $\eta = \dfrac{\Delta p_0 \cdot Q}{P_m} = \dfrac{\Delta p_0 \cdot Q}{M \cdot \omega}$ (7) | – |
| Flow coefficient | $\varphi$ | – | $\varphi = c_x / U$ (8) | $c_x$ = axial velocity; $U$ = blade peripheral speed |
| Loading (pressure) coefficient | $\psi$ | – | $\psi = \Delta p_0 / (\rho U^2)$ (8) | $U$ = blade peripheral speed |

### 4.2 Proposed Instrumentation for Measurement and Data Acquisition

The measurement chain follows the standard logical flow: physical sensor → analogue transducer → data acquisition (DAQ) system → post-processing and error analysis (Figure 1).

```text
Physical sensor  →  Analogue transducer  →  DAQ board                →  Processing
                                            (e.g. National Instruments)   (Python / PC)
```

*Figure 1. Measurement and data acquisition chain.*

The instruments proposed for each physical quantity, together with their technical specifications and the rationale for their selection, are listed in Table 2.

| Physical quantity | Proposed device / sensor | Specifications and rationale |
|---|---|---|
| Volumetric flow rate, $Q$ | Bellmouth inlet nozzle | Installed at the intake of the plenum chamber. The bellmouth offers a high discharge coefficient ($C_d \approx 0.98$) and minimal pressure loss, avoiding throttling of the flow at high flow rates (0.5-2.5 m³/s). |
| Differential pressure, $\Delta p$ | WIKA differential pressure transmitter (air2guide A2G-50 or DPT-10/20 series) | High-accuracy piezoresistive sensor for low differential pressures in air. Selectable full scale 0–250 Pa or 0–500 Pa; analogue output 4–20 mA or 0–10 V. The selected range must be verified against the design pressure rise ($\Delta p_0 \approx$ 100–120 Pa). |
| Static pressure taps | Wall static taps | Holes normal to the chamber wall, small diameter ($d < 1.5$ mm) with burr-free edges to avoid recirculation or parasitic vortices in the cavity that would alter the measurement ($L/d < 1.5$). |
| Temperature, $T_a$ | Pt100 resistance thermometer (or Type T/K thermocouple) | High-accuracy sensor (±0.1 °C) placed in the intake flow to continuously correct air density and viscosity. |
| Rotational speed, $N$ | Laser optical tachometer / incremental encoder | Contactless speed detection on the shaft, so as not to introduce parasitic friction in the torque measurement. |
| Torque, $M$ | Strain-gauge dynamic torque transducer | Flanged between the driving electric motor and the fan shaft. |
| Data acquisition (DAQ) | Multifunction DAQ board (e.g. National Instruments / Modbus) | Converts analogue signals into digital inputs, which are distributed and processed in Python. |

*Table 2. Proposed instrumentation*

### 4.3 Application of ISO 5801:2019 to the Axial Fan

#### 4.3.1 Test Rig Layout: Plenum Chamber Configuration

For a low-pressure, high-flow axial fan, the most suitable standardised configuration according to ISO 5801:2019 is the plenum-chamber test rig on the inlet side (Installation Category A or C). The layout is shown schematically in Figure 2.

```text
Ambient → Bellmouth → Plenum chamber    → Fan under test → Blast gate  → Exhaust
                      (honeycomb grid)    (axial fan unit)   (throttle)
```

*Figure 2. Schematic layout of the plenum-chamber test rig.*

The main elements of the rig are:

- **Air inlet:** ambient air enters the chamber through the bellmouth inlet nozzle.
- **Plenum chamber:** a large rectangular or circular volume with an area ratio greater than 10:1 with respect to the fan duct.
- **Flow conditioner (flow straightener / honeycomb):** turbulence-breaking grids and honeycomb straighteners installed inside the plenum damp inlet vortices and ensure a uniform velocity profile at the fan inlet.
- **Fan under test:** the radiator axial fan is flanged onto the outlet wall of the plenum.
- **Load regulation (blast gate / throttle valve):** a throttling damper at the discharge varies the circuit resistance, allowing the full characteristic curve to be measured from maximum flow (free delivery) to the blocked / stall condition.

### 4.3.2 Performance Correction and Scaling (Similarity)

Because the motor speed may vary slightly under load during the test, ISO 5801 requires all measured points to be rescaled to a constant reference speed $N_0$ by means of the similarity relations:

$$
Q_0 = Q \cdot \frac{N_0}{N} \qquad \text{(9)}
$$

$$
Y_0 = Y \cdot \left(\frac{N_0}{N}\right)^{2} \qquad \text{(10a)}
$$

$$
\Delta p_{0,0} = \Delta p_0 \cdot \left(\frac{N_0}{N}\right)^{2} \qquad \text{(10b)}
$$

$$
P_{m,0} = P_m \cdot \left(\frac{N_0}{N}\right)^{3} \qquad \text{(11)}
$$

$$
\eta_0 = \eta \qquad \text{(12)}
$$

Equation (10b) follows from (10a) since $Y = \Delta p_0 / \rho$ and the density is unchanged by the rescaling. Equation (12) states that the efficiency is invariant under the rescaling.

Rescaled points are then used to build the performance curves of the fan at the reference speed: total pressure rise $\Delta p_0$ versus $Q$, absorbed power $P_m$ versus $Q$, and efficiency $\eta$ versus $Q$.

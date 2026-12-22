
# Design of an Axial Fan for a Car Radiator – Team 5

## 1. Introduction

The objective of this project is to design an axial fan for a car radiator and to evaluate its performance using CFD. The work is organised in three parts: preliminary design (mean-line sizing), detailed design of the blades, and numerical validation of the resulting geometry.

### 1.1 Reference designs

- Ambdekar et al. (2014), *Design and Analysis of Engine Cooling Fan* – [201314DesignandAnalysisofEngineCoolingFan-Tushar.pdf](References/201314DesignandAnalysisofEngineCoolingFan-Tushar.pdf)
- Elhaj et al. (2024), *CFD Modeling of a Radiator Axial Fan for Air Flow* – [CFD_MODELING_OF_A_RADIATOR_AXIAL_FAN_FOR_AIR_FLOW_.pdf](References/CFD_MODELING_OF_A_RADIATOR_AXIAL_FAN_FOR_AIR_FLOW_.pdf)
- Pereira et al. (2021), *Improved Aerodynamics of a Hollow-Blade Axial Flow* – [Improved_Aerodynamics_of_a_Hollow-Blade_Axial_Flow-1.pdf](References/Improved_Aerodynamics_of_a_Hollow-Blade_Axial_Flow-1.pdf)
- SPAL VA18-AP71/LL-59A, Commercial 12 V automotive axial fan - [VA18-AP71-LL-59A-42S.pdf](References/VA18-AP71-LL-59A-42S.pdf)
- Domo PA66 technical information - [Domo_PA66_TECHNYL_A_218_V30_BK_34NG.pdf](References/Domo_PA66_TECHNYL_A_218_V30_BK_34NG.pdf)

![SPAL.png](images/SPAL.png)

### 1.2 Target specifications

The SPAL VA18-AP71/LL-59A is used as a commercial benchmark. Its external dimensions and performance curve provide a reference, while the blade geometry will be independently designed.
The preliminary design ranges below are based on the literature. 

| Parameter | Target range / value | Source |
|-----------|---------------------|--------|
| Flow rate $Q$ | 0.5 – 2.5 m³/s | Literature review |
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

The nominal static pressure rise of the reference SPAL fan is $73.5\ \mathrm{Pa}$. An approximate total pressure rise can be estimated using Bernoulli's equation:

$$
\Delta p_0 \approx \Delta p_s + \frac{1}{2}\rho V^2
$$

Assuming an air density of $1.2\ \mathrm{kg/m^3}$ and an axial velocity of $7.62\ \mathrm{m/s}$, this gives:

$$
\Delta p_0 \approx 73.5 + \frac{1}{2}(1.2)(7.62)^2
=108.33\ \mathrm{Pa}
$$

However, this is a simplified estimate because the outlet velocity contribution is not included due to the lack of available outlet data. Therefore, a total pressure rise of 100 Pa is adopted as a preliminary design assumption, as it is close to the estimated value while accounting for this uncertainty.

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
| Outlet tangential velocity $c_{\theta 2}$ | 3.70 m/s |
| Mean radius $r_m$ | 0.1434 m |
| Blade speed $U_m$ (mean) | 22.53 m/s |
| Blade speed $U_{\mathrm{tip}}$ | 30.24 m/s |
| Inlet relative velocity $W_1$ | 23.79 m/s |
| Outlet relative velocity $W_2$ | 20.32 m/s |
| Flow coefficient $\phi$ | 0.0880 |
| Pressure coefficient $\psi$ | 0.0228 |
| Pressure power $Q\Delta p$ | 78.9 W |
| Inlet relative angle $\beta_1$ | 71.32 deg |
| Outlet relative angle $\beta_2$ | 67.97 deg |





### Dimensionless performance coefficients
![diagramme_phi_psi.png](images/diagramme_phi_psi.png)

The dimensionless flow coefficient ($\phi$) and pressure coefficient ($\psi$) are used to characterize the operating range of different turbomachines. This operating point lies within the axial fan region of the diagram. This confirms that the selected design parameters are consistent with the expected operating range of an axial fan.

## Mean-Line 2D Cascade Sizing (D2)

This section documents the velocity triangles at the mean radius ($r_m = 0.1434\text{ m}$, $Z = 8$, $N = 1500\text{ RPM}$) and the preliminary two-dimensional cascade sizing for the radiator fan rotor, following the diffusion-factor and lift-loading workflow from Dixon & Hall and Lewis (1996).

### 1. Design Inputs

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Blade count | $Z$ | `8` |
| Mean radius | $r_m$ | `0.1434 m` |
| Rotational speed | $N$ | `1500 RPM` |
| Inlet relative flow angle | $\beta_1$ | `71.32°` |
| Outlet relative flow angle | $\beta_2$ | `67.97°` |
| Assumed drag coefficient | $C_D$ | `0.02` |
| Target lift coefficient | $C_{L,\text{target}}$ | `0.80` |
| Baseline diffusion factor limit | $DF_{\text{obj}}$ | `0.50` |

---

### 2. Velocity Triangles ($N = 1500\text{ RPM}$)

Assuming pure axial inlet flow ($\alpha_1 = 0^\circ$) and constant axial velocity ($c_x = c_{a1} = c_{a2}$):

- Angular and blade tangential speed:
  $$\Omega = \frac{2\pi N}{60} = 157.08\text{ rad/s}, \qquad U = \Omega r_m = 22.53\text{ m/s}$$
- Inlet triangle (station 1):
  $$c_x = \frac{U}{\tan\beta_1} = 7.62\text{ m/s}, \qquad W_1 = \frac{c_x}{\cos\beta_1} = 23.78\text{ m/s}$$
- Outlet triangle (station 2):
  $$W_2 = \frac{c_x}{\cos\beta_2} = 20.31\text{ m/s}, \qquad c_{\theta 2} = U - c_x\tan\beta_2 = 3.70\text{ m/s}$$
  $$C_2 = \sqrt{c_x^2 + c_{\theta 2}^2} = 8.47\text{ m/s}, \qquad \alpha_2 = \arctan\!\left(\frac{c_{\theta 2}}{c_x}\right) = 25.90^\circ$$

| Quantity | Inlet (1) | Outlet (2) | Unit |
| :--- | :---: | :---: | :---: |
| Tangential blade speed $U$ | `22.53` | `22.53` | m/s |
| Axial velocity $c_x$ | `7.62` | `7.62` | m/s |
| Absolute tangential component $c_\theta$ | `0.00` | `3.70` | m/s |
| Absolute velocity $C$ | `7.62` | `8.47` | m/s |
| Absolute flow angle $\alpha$ | `0.00°` | `25.90°` | deg |
| Relative velocity $W$ | `23.78` | `20.31` | m/s |
| Relative flow angle $\beta$ | `71.32°` | `67.97°` | deg |

![velocity_triangle.png](images/velocity_triangle.png)

---

### 3. Methodology & Sizing Steps

1. **Mean flow angle and cascade pitch**  
   At the mean radius, the circumferential pitch between adjacent blades is:

$$s = \frac{2\pi r_m}{Z} = \frac{2\pi(0.1434)}{8} = 0.11264\text{ m} = 112.64\text{ mm}$$

   Using the inlet and outlet relative angles, the mean flow angle $\beta_m$ is obtained from $\tan\beta_m = \frac{1}{2}(\tan\beta_1 + \tan\beta_2) \approx 2.715$, giving $\beta_m \approx 69.78^\circ$ ($\cos\beta_m \approx 0.346$).

2. **Diffusion-limited minimum chord (`DF_obj = 0.50`)**  
   To prevent suction-side boundary layer separation and keep acoustic noise under control, the Lieblein diffusion factor is written as:

$$DF = \left(1 - \frac{\cos\beta_1}{\cos\beta_2}\right) + \frac{1}{2}\frac{s}{l}\cos\beta_1(\tan\beta_1 - \tan\beta_2)$$

   Here, the axial deceleration term is approximately `0.146`. Starting from the baseline target `DF_obj = 0.50` sets a maximum pitch-to-chord ratio of $(s/l)_{\max} \approx 4.54$ and a minimum anti-stall chord of:

$$l_{\min,DF} = \frac{s}{(s/l)_{\max}} \approx 24.8\text{ mm}$$

   At this minimum chord, the blade loading reaches $C_L \approx 1.47$, which exceeds the recommended limit ($C_L \le 1.0$).

3. **Final chord selection driven by aerodynamic loading (`CL_target = 0.80`)**  
   The notebook recommends keeping $C_L \lesssim 1.0$. To add margin against off-design conditions typical of automotive radiator fans (core wake, varying flow rates), the chord is sized for $C_{L,\text{target}} = 0.80$ ($C_D = 0.02$) using:

$$C_L = 2\frac{s}{l}\cos\beta_m(\tan\beta_1 - \tan\beta_2) - C_D\tan\beta_m$$

   Solving for the required pitch-to-chord ratio gives $(s/l)_{\text{req}} \approx 2.54$, which corresponds to a required chord of **$44.3\text{ mm}$**. Rounding up slightly to a practical manufacturing value yields **$l = 45.0\text{ mm}$**.

4. **Verification of final solidity and diffusion factor**  
   With $l = 45.0\text{ mm}$:
   * Pitch-to-chord ratio: $s/l = 112.64 / 45.0 = 2.503$
   * Solidity: $\sigma = l/s = 0.400$
   * Actual lift coefficient: $C_L \approx 0.787$ (within target, below $1.0$)
   * Resulting diffusion factor: $DF_{\text{final}} \approx 0.341$ (comfortably below the `0.50` limit and well below the `0.60` stall threshold)

---

### 4. Summary of Selected Geometry

| Quantity | Value | Check |
| :--- | :---: | :--- |
| Blade count $Z$ | `8` | Fixed |
| Pitch $s$ | `112.64 mm` | At $r_m = 0.1434\text{ m}$ |
| Minimum chord $l_{\min,DF}$ (`DF_obj = 0.50`) | `24.8 mm` | Lower bound (stall) |
| Lift at minimum chord $C_L(l_{\min,DF})$ | `1.47` | Too high ($> 1.0$) |
| **Selected chord $l$** | **`45.0 mm`** | $l > l_{\min,DF}$ |
| Pitch-to-chord ratio $s/l$ | `2.503` | — |
| Solidity $\sigma = l/s$ | `0.400` | — |
| Lift coefficient $C_L$ | `0.787` | $\le 1.0$ (OK) |
| Final diffusion factor $DF_{\text{final}}$ | `0.341` | $\le 0.50$ (OK) |

### 5. Engineering Takeaway

The final chord ($45.0\text{ mm}$) satisfies both aerodynamic constraints simultaneously: it is **larger than the diffusion-limited minimum ($24.8\text{ mm}$)** and keeps blade loading comfortably below unity (**$C_L = 0.787$**). The resulting **$DF_{\text{final}} = 0.341$** provides a healthy margin against flow separation under disturbed radiator inflow without excessively increasing solidity and wetted-surface drag.


## Radial Equilibrium & Spanwise Blade Distribution (D3)

### 1. From Mean-Line (D2) to Spanwise Radial Equilibrium (D3)

In **D2**, the rotor was sized at a single mean radius ($r_m = 0.1434\text{ m}$), implicitly assuming uniform flow conditions and constant blade properties along the entire span.

In **D3**, this assumption is relaxed using the **inverse radial equilibrium method** adapted from Lewis's **RE-DES** code (*Turbomachines Performance Analysis*). Instead of treating the blade as uniform, the span from hub ($r_h$) to tip ($r_t$) is discretized into **10 radial sections**, allowing the velocity triangles, loading, and geometry to vary realistically along the blade.

- **Inputs:** Fluid density $\rho$, kinematic viscosity $\nu$, hub and tip radii ($r_h, r_t$), target flow rate $Q$, rotational speed $\omega$, target total-pressure rise $\Delta p_{0,\text{target}}$, number of blades $Z$, target diffusion factor $DF_{\text{target}}$, drag coefficient $C_D$, and the chosen swirl law $c_\theta(r)$.
- **Outputs (at each radial section):** Tangential and axial velocities ($c_\theta, c_x$), flow angles ($\alpha_2, \beta_1, \beta_2, \beta_m$), solidity $\sigma$, chord length $l$, lift coefficient $C_L$, mean relative velocity $W_m$, Euler/loss/net total-pressure rise ($\Delta p_{0,\text{Euler}}, \Delta p_{0,\text{loss}}, \Delta p_{0,\text{net}}$), efficiency, and chord Reynolds number $Re_l$.

The governing radial equilibrium equation is:

$$\frac{\text{d}}{\text{d}r} c_x(r)^2 = 2\left(\omega - \frac{c_\theta(r)}{r}\right)\frac{\text{d}(r c_\theta(r))}{\text{d}r}$$

which yields:

$$c_x(r) = \sqrt{f(r) + k}, \qquad f(r) = 2\int_{r_h}^{r}\left(\omega - \frac{c_\theta(r)}{r}\right)\text{d}(r c_\theta(r))$$

---

### 2. Swirl Law Choice: Mixed Vortex

A **mixed vortex** swirl distribution combines a linear (forced-vortex-like) component with an inverse-radius (free-vortex) component:

$$c_\theta(r) = A(r - r_{\text{rms}}) + \frac{B}{r}$$

where:

$$B = c_{\theta,\text{rms}}\,r_{\text{rms}}, \qquad A = \frac{\Delta c_\theta}{r_t - r_h} + \frac{B}{r_t r_h}$$

Here, $\Delta c_\theta$ controls the tangential velocity variation between hub and tip (in the notebook, `flow_type = "mixed"` with `delta_ctheta = 1`).

**Why mixed vortex was selected:**
- **Balanced hub-to-tip loading:** A pure free vortex ($c_\theta \propto 1/r$) forces high swirl and excessive twist near the hub, whereas a pure forced vortex ($c_\theta \propto r$) concentrates work at the tip. A mixed vortex compromises between the two.
- **Controlled axial velocity profile:** Adjusting $\Delta c_\theta$ allows tuning the radial distribution of $c_x(r)$ and flow angles ($\beta_1, \beta_2$), avoiding flow reversal near the hub while preserving realistic chord and solidity values.
- **Practical manufacturing & efficiency:** Reducing extreme hub-to-tip twist improves manufacturability and helps limit secondary-flow and tip-vortex losses.

---

### 3. Numerical Method

1. **Swirl & integral term:** Using the mixed-vortex law $c_\theta(r)$, the integral term $f(r)$ is evaluated numerically with `cumulative_trapezoid`.
2. **Constant $k$ & flow-rate closure:** An initial value of $k$ is estimated at $r_{\text{rms}}$ assuming $c_x(r_{\text{rms}}) \approx \overline{c_x}$. Then `scipy.optimize.brentq` refines $k$ so that the integrated flow rate $Q = 2\pi \int_{r_h}^{r_t} r c_x(r)\,\text{d}r$ matches the target flow rate.
3. **Spanwise aerodynamics:** At each of the 10 radial stations, the code computes the flow angles, determines solidity $\sigma$ from $DF_{\text{target}}$, deduces the chord $l = \sigma (2\pi r / Z)$, evaluates $C_L$ (including $C_D$), estimates pressure rise/losses/efficiency, and computes the local Reynolds number $Re_l$.

---

### 4. Spanwise Results Table

| Sec | Radius (m) | $c_\theta$ (m/s) | $c_x$ (m/s) | $\alpha_2$ (deg) | $\beta_1$ (deg) | $\beta_2$ (deg) | $\beta_m$ (deg) | Solidity | $C_L$ | Chord (mm) | $W_m$ (m/s) | $\Delta p_{0,\text{Euler}}$ (Pa) | $\Delta p_{0,\text{loss}}$ (Pa) | $\Delta p_{0,\text{net}}$ (Pa) | Efficiency | $Re_l$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0.064` | `2.790` | `2.194` | `51.809` | `77.686` | `73.189` | `75.778` | `0.836` | `0.500` | `42.0` | `8.932` | `33.653` | `5.889` | `27.764` | `0.825` | `25156` |
| `1` | `0.078` | `2.273` | `2.168` | `46.354` | `80.002` | `77.796` | `79.007` | `0.571` | `0.560` | `35.0` | `11.368` | `33.534` | `5.030` | `28.504` | `0.850` | `26680` |
| `2` | `0.093` | `2.082` | `2.937` | `35.341` | `78.581` | `76.735` | `77.726` | `0.431` | `0.607` | `31.0` | `13.813` | `36.330` | `4.643` | `31.687` | `0.872` | `28859` |
| `3` | `0.107` | `2.088` | `4.109` | `26.932` | `76.241` | `74.376` | `75.366` | `0.330` | `0.701` | `28.0` | `16.265` | `42.040` | `4.146` | `37.894` | `0.901` | `30021` |
| `4` | `0.121` | `2.219` | `5.435` | `22.212` | `74.055` | `72.077` | `73.122` | `0.291` | `0.749` | `28.0` | `18.721` | `50.665` | `4.217` | `46.448` | `0.917` | `34556` |
| `5` | `0.135` | `2.437` | `6.823` | `19.658` | `72.212` | `70.081` | `71.204` | `0.277` | `0.771` | `29.0` | `21.177` | `62.204` | `4.634` | `57.570` | `0.926` | `41645` |
| `6` | `0.150` | `2.717` | `8.239` | `18.253` | `70.687` | `68.384` | `69.598` | `0.276` | `0.780` | `32.0` | `23.634` | `76.658` | `5.302` | `71.356` | `0.931` | `51069` |
| `7` | `0.164` | `3.043` | `9.667` | `17.472` | `69.425` | `66.942` | `68.251` | `0.280` | `0.782` | `36.0` | `26.088` | `94.027` | `6.179` | `87.848` | `0.934` | `62781` |
| `8` | `0.178` | `3.403` | `11.099` | `17.044` | `68.373` | `65.709` | `67.114` | `0.288` | `0.780` | `40.0` | `28.540` | `114.310` | `7.247` | `107.063` | `0.937` | `76792` |
| `9` | `0.193` | `3.790` | `12.533` | `16.823` | `67.486` | `64.644` | `66.145` | `0.298` | `0.775` | `45.0` | `30.991` | `137.508` | `8.497` | `129.011` | `0.938` | `93135` |

---

### 5. Results Analysis & Critical Review

- **Lift coefficient ($C_L$):** Ranges from `0.500` at the hub to `0.782` near the outer span (section `7`). The values remain well-behaved and coherent with the targeted design range (`0.8–0.9`), confirming that the blade loading stays below the separation limit while operating close to the optimal lift range over most of the blade.
- **Solidity ($\sigma$):** Ranges from `0.836` at the hub down to a minimum of `0.276` at section `6`, before increasing slightly to `0.298` at the tip. This reflects the higher solidity required near the hub to support the flow turning without exceeding the diffusion limit.
- **Chord length ($l$):** Ranges from `28.0 mm` (sections `3`–`4`) to `45.0 mm` at the tip (with `42.0 mm` at the hub), giving a smooth, manufacturable blade planform across the span.
- **Reynolds number ($Re_l$):** Ranges from `25,156` at the hub to `93,135` at the tip. Because the inner sections operate in a relatively low-$Re_l$ regime, viscous/transitional effects (such as laminar separation) should be kept in mind during the subsequent profile selection and CFD validation.

## Radial Equilibrium & Spanwise Blade Distribution (D3)

This section documents the inverse radial-equilibrium workflow adapted from Lewis's **RE-DES** formulation (`brentq` flow-rate closure) and summarizes the resulting 10-station spanwise table. It complements—rather than replaces—the D2 mean-line baseline ($Z = 8$, $r_m = 0.1434\text{ m}$, $N = 1500\text{ RPM}$, $l = 45.0\text{ mm}$, $C_L \approx 0.787$, $DF_{\text{final}} \approx 0.341$), since the spanwise table reflects a distinct D3 operating/geometry configuration (e.g., different `DF_target`, `CD`, blade count, or speed in the notebook inputs).

### 1. Swirl Law Choice: Free Vortex

A **free vortex** swirl distribution imposes a constant angular momentum (circulation) along the span:

$$c_\theta(r) = \frac{B}{r}, \qquad B = c_{\theta,\text{rms}}\,r_{\text{rms}}$$

**Why free vortex was selected for this design:**
- **Uniform work / radial loading consistency:** With constant $r c_\theta$ at rotor exit (assuming uniform axial inlet), the Euler work input $\Delta h_0 = \omega r c_\theta$ stays balanced across the span without forcing extreme hub/tip swirl gradients.
- **Simplified radial equilibrium:** In inviscid radial equilibrium, a free-vortex distribution naturally favors a flatter axial velocity profile $c_x(r)$ than forced or mixed vortices, reducing spanwise flow distortion across the radiator core.
- **Acoustic & off-design margin:** Avoiding high tip swirl helps limit tip-vortex strength and tonal noise, while remaining a standard reference baseline before testing forced, mixed, or prescribed distributions.

*(Note: The code snippet in D3 also includes `forced`, `constant`, `mixed`, `arbitrary`, and `table` options; in the notebook JSON excerpt, `flow_type = "mixed"` was shown as a template example, whereas the design choice documented here is **free vortex**.)*

### 2. Numerical Method

1. **Swirl & integral term:** Using the free-vortex law $c_\theta(r) = B/r$, the integral term $f(r)$ is evaluated via `cumulative_trapezoid`.
2. **Constant $k$ & flow-rate matching:** An initial $k$ at $r_{\text{rms}}$ is refined with `scipy.optimize.brentq` so that $Q = 2\pi \int_{r_h}^{r_t} r c_x(r)\,\text{d}r$ matches the target flow rate.
3. **Spanwise aerodynamics:** At each station, the code computes $\alpha_2$, $\beta_1$, $\beta_2$, $\beta_m$, solidity $\sigma$ (from the D3 diffusion target), chord $l = \sigma (2\pi r / Z)$, lift coefficient $C_L$ (accounting for $C_D$), Euler pressure rise $\Delta p_{0,\text{Euler}} = \rho \omega r c_\theta$, loss $\Delta p_{0,\text{loss}}$, net pressure rise $\Delta p_{0,\text{net}}$, efficiency, and $Re_l$.

### 3. Spanwise Results Table

| Sec | Radius (m) | $c_\theta$ (m/s) | $c_x$ (m/s) | $\alpha_2$ (deg) | $\beta_1$ (deg) | $\beta_2$ (deg) | $\beta_m$ (deg) | Solidity | $C_L$ | Chord (mm) | $W_m$ (m/s) | $\Delta p_{0,\text{Euler}}$ (Pa) | $\Delta p_{0,\text{loss}}$ (Pa) | $\Delta p_{0,\text{net}}$ (Pa) | Efficiency | $Re_l$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0.064` | `2.790` | `2.194` | `51.809` | `77.686` | `73.189` | `75.778` | `0.836` | `0.500` | `42.0` | `8.932` | `33.653` | `5.889` | `27.764` | `0.825` | `25156` |
| `1` | `0.078` | `2.273` | `2.168` | `46.354` | `80.002` | `77.796` | `79.007` | `0.571` | `0.560` | `35.0` | `11.368` | `33.534` | `5.030` | `28.504` | `0.850` | `26680` |
| `2` | `0.093` | `2.082` | `2.937` | `35.341` | `78.581` | `76.735` | `77.726` | `0.431` | `0.607` | `31.0` | `13.813` | `36.330` | `4.643` | `31.687` | `0.872` | `28859` |
| `3` | `0.107` | `2.088` | `4.109` | `26.932` | `76.241` | `74.376` | `75.366` | `0.330` | `0.701` | `28.0` | `16.265` | `42.040` | `4.146` | `37.894` | `0.901` | `30021` |
| `4` | `0.121` | `2.219` | `5.435` | `22.212` | `74.055` | `72.077` | `73.122` | `0.291` | `0.749` | `28.0` | `18.721` | `50.665` | `4.217` | `46.448` | `0.917` | `34556` |
| `5` | `0.135` | `2.437` | `6.823` | `19.658` | `72.212` | `70.081` | `71.204` | `0.277` | `0.771` | `29.0` | `21.177` | `62.204` | `4.634` | `57.570` | `0.926` | `41645` |
| `6` | `0.150` | `2.717` | `8.239` | `18.253` | `70.687` | `68.384` | `69.598` | `0.276` | `0.780` | `32.0` | `23.634` | `76.658` | `5.302` | `71.356` | `0.931` | `51069` |
| `7` | `0.164` | `3.043` | `9.667` | `17.472` | `69.425` | `66.942` | `68.251` | `0.280` | `0.782` | `36.0` | `26.088` | `94.027` | `6.179` | `87.848` | `0.934` | `62781` |
| `8` | `0.178` | `3.403` | `11.099` | `17.044` | `68.373` | `65.709` | `67.114` | `0.288` | `0.780` | `40.0` | `28.540` | `114.310` | `7.247` | `107.063` | `0.937` | `76792` |
| `9` | `0.193` | `3.790` | `12.533` | `16.823` | `67.486` | `64.644` | `66.145` | `0.298` | `0.775` | `45.0` | `30.991` | `137.508` | `8.497` | `129.011` | `0.938` | `93135` |

### 4. Key Observations & Caveats

- **Spanwise trends:** Axial velocity $c_x$ rises from hub (`2.194 m/s`) to tip (`12.533 m/s`), while $\Delta p_{0,\text{net}}$ increases from `27.764 Pa` to `129.011 Pa`.
- **Mid-span comparison:** Section `6` ($r = 0.150\text{ m}$) is closest to the D2 mean radius ($0.1434\text{ m}$), with $\beta_1 = 70.687^\circ$, $\beta_2 = 68.384^\circ$, and $C_L = 0.780$, though its chord (`32.0 mm`) differs from D2 (`45.0 mm`) because D3 sizes $\sigma$ from its diffusion target rather than `CL_target = 0.80`.
- **Low-$Re_l$ inner sections:** Sections `0`–`5` operate below $Re_l \approx 4.2 \times 10^4$, where laminar separation/transition effects can make constant-$C_D$ loss estimates optimistic.
- **Note on `chord_data` interpolation:** In `solve_fan`, `chord_data` is computed from interpolated `solidity_data` and `bladespace_data` rather than directly interpolating `chord`, which is worth noting for reproducibility.

### 2.3 Radial Equilibrium Design (Free Vortex Analysis)

### Theoretical Framework (Adapted from Lewis, *RE-DES*)
In the inverse radial equilibrium formulation for a rotor, the axial velocity profile $c_x(r)$ is obtained from the prescribed swirl distribution $c_\theta(r)$:

$$\frac{\mathrm{d}}{\mathrm{d}r}\,c_x(r)^2 = 2\left(\omega - \frac{c_\theta(r)}{r}\right)\frac{\mathrm{d}(r c_\theta(r))}{\mathrm{d}r}$$

$$c_x(r) = \sqrt{f(r) + k}, \qquad f(r) = 2\int_{r_h}^{r}\left(\omega - \frac{c_\theta(r)}{r}\right)\mathrm{d}(r c_\theta(r))$$

Under a **free vortex** law ($c_\theta r = B = c_{\theta,\mathrm{rms}} r_{\mathrm{rms}}$), the radial integral term $f(r)$ stays flat along the span, so the axial velocity remains uniform. Solidity $\sigma$ and lift coefficient $C_L$ are then computed along the blade from the diffusion factor constraint ($DF < 0.6$) and drag assumption:

$$\sigma = \frac{\cos\beta_1(\tan\beta_1 - \tan\beta_2)}{2\,DF - 2\left[1 - \frac{\cos\beta_1}{\cos\beta_2}\right]}, \qquad C_L = \frac{2\cos\beta_m(\tan\beta_1 - \tan\beta_2)}{\sigma} - C_D\tan\beta_m$$

- **Initial vs. refined $k$**: The first estimate $k = c_{x,\mathrm{rms}}^2 - f(r_{\mathrm{rms}})$ already gives $58.0595\ \text{m}^2/\text{s}^2$, and `brentq` root-finding on $Q_{\mathrm{data}} - Q(k) = 0$ confirms the same constant to match $Q = 0.789\ \text{m}^3/\text{s}$.

---

### Operating Point & Global Results
- **Geometry & kinematics**: $r_h = 0.064\ \text{m}$, $r_t = 0.1925\ \text{m}$ ($h = 0.3325$), $r_{\mathrm{rms}} = 0.1434\ \text{m}$, $Z = 8$, $\omega = 1500\ \text{rpm}$, $c_{\theta,\mathrm{rms}} = 3.6984\ \text{m/s}$, $c_{x,\mathrm{rms}} = 7.6197\ \text{m/s}$.
- **Swirl law**: Free vortex with $B = 0.5305\ \text{m}^2/\text{s}$ and $k = 58.0595\ \text{m}^2/\text{s}^2$.
- **Flow & pressure performance**:
  - $Q = 0.789\ \text{m}^3/\text{s}$ (`error = 0.0e+00 %`)
  - $\Delta p_{0,\mathrm{avg}} = 100.00\ \text{Pa}$ (Euler)
  - $\Delta p_{0,\mathrm{avg,net}} = 93.48\ \text{Pa}$ (`error = 6.5e+00 %` vs. $100\ \text{Pa}$ target)
  - $\eta_{\mathrm{avg}} = 93.48\ \%$

---

### Spanwise Summary (All Stations)

| Sec | Radius (m) | c_theta (m/s) | c_x (m/s) | alpha_2 (deg) | beta_1 (deg) | beta_2 (deg) | beta_m (deg) | Solidity | CL | Chord (mm) | Wm (m/s) | Delta p0_Euler (Pa) | Delta_p0_loss (Pa) | Delta_p0_net (Pa) | efficiency | Reynolds number |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0.064 | 2.790 | 2.194 | 51.809 | 77.686 | 73.189 | 75.778 | 0.836 | 0.500 | 42.0 | 8.932 | 33.653 | 5.889 | 27.764 | 0.825 | 25156 |
| 1 | 0.078 | 2.273 | 2.168 | 46.354 | 80.002 | 77.796 | 79.007 | 0.571 | 0.560 | 35.0 | 11.368 | 33.534 | 5.030 | 28.504 | 0.850 | 26680 |
| 2 | 0.093 | 2.082 | 2.937 | 35.341 | 78.581 | 76.735 | 77.726 | 0.431 | 0.607 | 31.0 | 13.813 | 36.330 | 4.643 | 31.687 | 0.872 | 28859 |
| 3 | 0.107 | 2.088 | 4.109 | 26.932 | 76.241 | 74.376 | 75.366 | 0.330 | 0.701 | 28.0 | 16.265 | 42.040 | 4.146 | 37.894 | 0.901 | 30021 |
| 4 | 0.121 | 2.219 | 5.435 | 22.212 | 74.055 | 72.077 | 73.122 | 0.291 | 0.749 | 28.0 | 18.721 | 50.665 | 4.217 | 46.448 | 0.917 | 34556 |
| 5 | 0.135 | 2.437 | 6.823 | 19.658 | 72.212 | 70.081 | 71.204 | 0.277 | 0.771 | 29.0 | 21.177 | 62.204 | 4.634 | 57.570 | 0.926 | 41645 |
| 6 | 0.150 | 2.717 | 8.239 | 18.253 | 70.687 | 68.384 | 69.598 | 0.276 | 0.780 | 32.0 | 23.634 | 76.658 | 5.302 | 71.356 | 0.931 | 51069 |
| 7 | 0.164 | 3.043 | 9.667 | 17.472 | 69.425 | 66.942 | 68.251 | 0.280 | 0.782 | 36.0 | 26.088 | 94.027 | 6.179 | 87.848 | 0.934 | 62781 |
| 8 | 0.178 | 3.403 | 11.099 | 17.044 | 68.373 | 65.709 | 67.114 | 0.288 | 0.780 | 40.0 | 28.540 | 114.310 | 7.247 | 107.063 | 0.937 | 76792 |
| 9 | 0.193 | 3.790 | 12.533 | 16.823 | 67.486 | 64.644 | 66.145 | 0.298 | 0.775 | 45.0 | 30.991 | 137.508 | 8.497 | 129.011 | 0.938 | 93135 |
#### 4. Critical Discussion
- **Mass flow & radial equilibrium**: The free vortex law keeps $c_x = 7.620\ \text{m/s}$ uniform and satisfies the target flow rate with zero error (`0.0e+00 %`) and a uniform Euler head of $100.00\ \text{Pa}$.
- **Hub geometry & solidity**: High inner swirl ($c_\theta = 8.289\ \text{m/s}$) and large deflection ($\beta_1 - \beta_2 \approx 39.8^\circ$) produce $\sigma = 16.416$ and a chord of $825\ \text{mm}$ at the hub, which is impractical for packaging and blade spacing.
- **Spanwise loading & net pressure**: Lift is strongly skewed from $C_L = 0.089$ at the hub to $C_L = 1.239$ at the tip (increasing tip stall and noise risk), while viscous losses pull the average net pressure rise down to $93.48\ \text{Pa}$, so reaching $100\ \text{Pa}$ net requires iterating on the target Euler pressure rise (or $B$).


### 2.4 Direct Radial Equilibrium Method & Inverse–Direct Verification

### Method & Purpose
The direct radial equilibrium solver reformulates the rotor equilibrium problem in differential form to reconstruct the spanwise axial velocity $c_x(r)$ from a prescribed relative outlet flow-angle distribution $\beta_2(r)$ (interpolated via `CubicSpline` onto $m = 600$ radial points). At each iteration, the integral term $L(r)$ is updated with under-relaxation alongside $(K_1, K_2)$ until convergence ($\text{tol} = 10^{-6}$), from which the tangential velocity $c_\theta(r) = \omega r - c_x\tan\beta_2$ and local Euler pressure rise $\Delta p_0(r) = \rho\omega r c_\theta(r)$ are recovered.

Running this direct check after the inverse free-vortex design serves two purposes:
- **Numerical closure**: Confirming that the discretization, spline interpolation, and root-finding/iterative constants do not introduce drift between the design specification and the resulting flow field.
- **Physical consistency**: Verifying that the $\beta_2(r)$ blade-exit angle distribution actually sustains the target mass flow rate ($Q = 0.789\ \text{m}^3/\text{s}$, $2840.4\ \text{m}^3/\text{h}$) and area-weighted pressure rise ($\Delta p_{0,\text{avg}} = 100.00\ \text{Pa}$) under radial equilibrium.

### Convergence & Global Agreement with the Inverse Design
- **Convergence**: Reached in **15 iterations** ($K_1 = 7.619752$, $K_2 = 7.619748$, final error `9.05e-05 %`).
- **Mass flow & head**: $Q_{\text{calc}} = 2840.4\ \text{m}^3/\text{h}$ (`error = 6.98e-05 %` vs. target) and $\Delta p_{0,\text{avg}} = 100.00\ \text{Pa}$ (`error = 0.00 %` vs. target), matching the `0.0e+00 %` flow error obtained in the inverse `brentq` formulation.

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

### Analysis of Results vs. Inverse Design
- **Spanwise fidelity**: Across all ten stations, $c_x$ stays flat at $7.620\ \text{m/s}$, $c_\theta$ decays strictly as $B/r$ (from $8.289\ \text{m/s}$ at the hub to $2.756\ \text{m/s}$ at the tip), and $\beta_1$ matches the inverse angles to three decimal places.
- **Residual discretization ripple**: Local $\Delta p_0$ sits at $99.996\text{–}100.000\ \text{Pa}$ (`~0.004 %` max deviation), showing minor spline/finite-difference sensitivity on $\mathrm{d}(r\tan\beta_2)/\mathrm{d}r$ that has no practical impact on performance.
- **What the check does not resolve**: Because the direct solver evaluates Euler equilibrium from $\beta_2(r)$ without profile-loss feedback, it confirms mathematical invertibility of the free-vortex kinematics rather than manufacturability—leaving hub chord/solidity, tip-skewed $C_L$, and the $93.48\ \text{Pa}$ net pressure rise as open design constraints.


### 2.5 Geometry description of all parts of the axial fan

The designed fan is inspired by the commercial SPAL VA18-AP71/LL-59A, used as a dimensional and performance reference.

The fan consists of a central hub and eight equally spaced blades. The blades will be designed using five radial NACA 65 airfoil sections, with spanwise variations in chord length, camber and stagger angle.
The main components of the assembly are:
- **Hub:** central cylindrical body supporting the blades, with a rear axial extension intended to accommodate the motor.
- **Blades:** eight twisted and cambered blades designed from the radial aerodynamic analysis.
- **Shroud:** outer enclosure surrounding the rotor and guiding the airflow.
- **Motor and supports:** intended to complete the mechanical assembly. They are not explicitly included in the current aerodynamic CFD model.

The main geometrical characteristics are summarized :

| Component | Parameter | Symbol | Value |
|---|---|---|---:|
| Fan | Outer diameter | $D$ | 385 mm |
| Fan | Hub diameter | $D_h$ | 128 mm |
| Fan | Number of blades | $Z$ | 8 |
| Hub | Axial length | $L_h$ | 110 mm |
| Blades | Airfoil family | – | NACA 65 |
| Blades | Number of radial sections | – | 5 |
| Blades | Relative thickness | $t/c$ | 12% |
| Blades | Chord length range | $c$ | 28–45 mm |
| Blades | Stagger angle range | $\xi$ | 63.68–70.66° |
| Blades | Maximum camber range | $f_{\max}/c$ | 1.99–3.11% |

The blade profiles were generated using a NACA 65-based geometry with a relative thickness of 12%  using the NeuralFoil aerodynamic analysis tool. For each section, a target lift coefficient was selected according to the local design conditions, and the corresponding camber and design angle of attack were determined.

The lift coefficient was evaluated as a function of the angle of attack to identify a suitable operating point on the pre-stall part of the aerodynamic curve. The resulting camber varies along the blade span, from 1.99% to 3.11% of the chord. 

![exnaca.png](images/exnaca.png)


### 2.6 Materials and characteristics

The fan blades can be made of PA66-GF30 (30% glass fibre reinforced polyamide 66). This material is commonly used in automotive applications, including cooling fans. It offers good mechanical strength, stiffness and thermal resistance, making it suitable for the operating conditions of an automotive radiator fan.
The material is chsoen according to the technical information provided by [DOMO Chemicals – TECHNYL](https://www.domochemicals.com/). Its mechanical properties are not directly considered in the present CFD simulations, which assume rigid surfaces.


 
## 3. CFD

### 3.1 Preliminary airfoil study

![airfoil.png](images/airfoil.png)

A preliminary 2D airfoil model was considered as a first step in the CFD study.
A NACA 65 airfoil was selected for the blade geometry at mean radius using the Python generation code provided.
The maximum camber is determined from the camber angle obtained from the mean-line analysis, which is $\theta = 9.87^\circ$.

Assuming a circular-arc camber line, the maximum camber ratio is calculated as:

$$
\frac{f_{\max}}{l}=\frac{1}{2}\tan\left(\frac{\theta}{4}\right)\approx 0.02155
$$

Therefore, the maximum camber is approximately 2.16% of the chord.

The Python generator uses a parameter called `design_CL` to control the camber geometry. By adjusting this parameter, a value of approximately 0.542 is selected to obtain the required maximum camber.
The airfoil is generated with a relative thickness of 12% and 201 points and then imported into Onshape.
Unlike the initial NACA 65(1)-212 profile, this approach allows the mean camber to be directly adapted to the aerodynamic parameters obtained from the mean line analysis.
Therefore, the generated blade profile, at the mean radius of the fan, is a NACA 65-C054-12 airfoil. Its chord has been rescaled to 34.56 mm, corresponding to the chord obtained from the preliminary mean-line analysis. The spanwise dimension of the model is 40 mm.
This preliminary model provides a simplified geometry for mesh refinement. However, an isolated airfoil does not account for the aerodynamic interactions between adjacent blades.
For this reason, the main aerodynamic investigation is carried out using a 2D blade cascade, which better represents the flow through the fan rotor. So the airfoil is rotated by the stagger angle 66.38degrees around the z-axis.

### 3.2 2D Cascade simulation

### Mesh description

A Hex-dominant parametric mesh is used in SimScale and the resolution of the bounding box is 100x10x1. 
The background mesh domain is defined as : 
- In the upstream direction : 5 times the chord (0.17 m)
- In the downstream direction : 15 times the chord (0.52 m)
- In the top and bottom directions : from -s/2 to s/2 (56.3 mm)
- In the z direction : airfoil dimension (0.04m)

Three refinement strategies were used to improve the mesh resolution around the airfoil and in the wake region :
- Wake region refinement (Level 2): A refinement box was defined downstream of the airfoil to capture the wake development, velocity gradients and flow separation.
- Surface refinement (Level 4): The airfoil surface was locally refined to improve the representation of its geometry, particularly around the leading and trailing edges.
- Boundary layer refinement: Inflation layers were added along the airfoil surface to capture boundary layer effects. The mesh was configured with 10 layers, an expansion ratio of 1.2 and a thickness parameter of 0.3.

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
Re_l=\frac{\rho W_1 l}{\mu}\approx 5.45\times10^4
$$

The first-layer height was selected to target a $y^+$ value close to 1, which is suitable for a wall-resolved SST $k-\omega$ turbulence model.

The theoretical first-cell-centre distance can be estimated from:

$$
y_1=\frac{y^+\nu}{u_\tau} \approx 0.011 mm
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
- Inlet: $p_{s,in}=-72.57\ \mathrm{Pa}$
- Outlet: $p_{s,out}=0\ \mathrm{Pa}$

The static pressure variation is therefore:

$$
\Delta p_s=p_{s,out}-p_{s,in}=72.57\ \mathrm{Pa}
$$

The same procedure was applied to the total pressure field. The average values obtained are:

- Inlet: $p_{0,in}=268.55\ \mathrm{Pa}$
- Outlet: $p_{0,out}=261.82\ \mathrm{Pa}$

The total pressure variation is:

$$
\Delta p_0=p_{0,out}-p_{0,in}=-6.73\ \mathrm{Pa}
$$

The results show a static pressure increase of $72.57\ \mathrm{Pa}$, which is close to the nominal static pressure rise of the reference SPAL fan ($73.5\ \mathrm{Pa}$). 
Meanwhile, the total pressure decreases by $6.73\ \mathrm{Pa}$, indicating aerodynamic losses within the stationary cascade. 
The pressure rise across the cascade cannot be directly interpreted as the total pressure rise generated by the rotating fan.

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
\overline{W}_{2x}=7.63\ \mathrm{m/s}
$$

$$
\overline{W}_{2y}=19.49\ \mathrm{m/s}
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
\boxed{\beta_{2,\mathrm{CFD}}=68.62^\circ}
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
\approx 2.70^\circ
$$

The cascade produces flow turning as initially expected. 

#### 3. Aerodynamic forces and coefficients

The aerodynamic forces acting on the airfoil were obtained from the SimScale force monitor and exported to a CSV file.

Following the C3 methodology, the mean forces were calculated using the last 200 records of the simulation in order to reduce the influence of the initial transient.

The resulting average force components are:

$$
F_x=-0.330889\ \mathrm{N}
$$

$$
F_y=0.134379\ \mathrm{N}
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
\beta_m\approx70.05^\circ
$$

$$
W_m\approx22.34\ \mathrm{m/s}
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
C_L=\frac{L}{\frac{1}{2}\rho W_m^2lb}=0.86237
$$

$$
C_D=\frac{D}{\frac{1}{2}\rho W_m^2lb}=0.03247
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
\boxed{DF=0.3312}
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
| Minimum $y^+$ | 0.353 |
| Average $y^+$ | 1.779 |
| Maximum $y^+$ | 15.45|

The average value is close to the target of $y^+\approx1$, which is appropriate for a wall-resolved SST $k-\omega$ approach.

However, the maximum value reaches approximately $15.45$ near the trailing edge. This indicates that the near-wall resolution is locally less satisfactory in this region, which may be related to the difficulty of generating a suitable mesh around the trailing edge.

Overall, the wall resolution is encouraging, although the local maximum should be considered when interpreting the aerodynamic results. The mesh will be further assessed during the grid convergence study.

#### 6. Mechanical efficiency

The mechanical efficiency of the 2D cascade was estimated following the methodology presented in the C3 course notebook.

The volumetric flow rate was calculated using the axial velocity, blade span and blade pitch:

$$
Q = c_x \ b \ s
$$

The hydraulic power was then obtained from the mean static pressure at the inlet:

$$
P_H = P_{\text{inlet}} \ Q = 2.49 \text{W}
$$

where $P_{\text{inlet}} = 72.57\ \text{Pa}$ corresponds to the area-averaged static pressure on the inlet boundary.

The mechanical power was calculated using the mean blade peripheral velocity and the tangential force:

$$
P_m = U_m \ F_y = 3.028 W
$$

Finally, the mechanical efficiency was defined as:

$$
\eta = \frac{P_H}{P_m} = 82.28 %
$$

The efficiency of 82.28% is still preliminary. It uses static pressure difference.


### 3.3 Preliminary Design and CFD Assessment

| Parameter | Theoretical value | CFD result |
|---|---:|---:|
| Outlet flow angle $\beta_2$ | 67.97° | 68.62° |
| Lift coefficient $C_L$ | 0.787 |0.862 |
| Drag coefficient $C_D$ | 0.020| $0.032$ |
| Diffusion factor $DF$ | 0.341 | 0.33 |
| Static pressure variation $\Delta p_s$ | SPAL : 73.5 Pa | $72.57\ \mathrm{Pa}$ |
| Total pressure variation $\Delta p_0$ | - | $-6.73\ \mathrm{Pa}$ |
| Average $y^+$ | 1.0 | $1.779$ |
| Maximum $y^+$ | - | $15.45$ |


The 2D cascade simulation provides a first assessment of the aerodynamic behaviour of the designed NACA 65-C054-12 blade profile. The blade was tested using an inlet relative velocity of approximately 23.79 m/s, with an inlet flow angle of 71.32° and a theoretical outlet flow angle of 67.97°.

The CFD results show a static pressure increase of 72.57 Pa between the inlet and outlet, which is close to the reference fan's nominal static pressure rise of 73.5 Pa. However, the total pressure decreases by 6.73 Pa. This is consistent with the presence of aerodynamic losses in a stationary cascade: the blades redirect the flow and contribute to static pressure recovery, but they do not supply mechanical energy to the fluid.

The outlet velocity components are $\(W_{2x}=7.63\ \mathrm{m/s}\)$ and $\(W_{2y}=19.49\ \mathrm{m/s}\)$, corresponding to an outlet flow angle of 68.62°. This is close to the theoretical mean-line value of 67.97°, with a difference of approximately 0.65°. This agreement suggests that the cascade achieves the intended flow deflection.

The calculated lift and drag coefficients are respectively $\(C_L=0.862\)$ close to the target and $\(C_D=0.0325\)$, while the diffusion factor is 0.331, compared with the initial design target of 0.4. These results provide useful information about the aerodynamic loading and losses associated with the selected blade profile.

Nevertheless, the 2D cascade model has important limitations. It represents a stationary blade row and does not account for the actual rotation of the fan, radial variations in blade speed. Consequently, the static pressure rise obtained in the cascade cannot directly be interpreted as the total pressure rise or overall performance of the rotating fan.

The next step is therefore to perform a 3D simulation of the complete rotating fan. Unlike the stationary cascade, the rotor transfers mechanical energy to the air through the rotation of its blades. The 3D simulation will make it possible to evaluate the resulting total pressure rise, volumetric flow rate, aerodynamic losses and overall fan performance. It will also reveal three-dimensional effects that cannot be captured by the 2D model.

The 2D results will thus serve as a reference for assessing the blade profile and its aerodynamic behaviour, while the 3D simulation will determine whether the complete fan can achieve the required operating point.


### 3.4 Grid Convergence Index (GCI) Analysis

A grid convergence study was performed to evaluate the sensitivity of the aerodynamic force coefficients to the mesh resolution. Following the methodology presented in the course notebook C2, three meshes were considered: coarse, medium and fine.

Since the computational domain is geometrically three-dimensional but represents a two-dimensional flow, the number of faces on the $z$-boundary was used to estimate the number of two-dimensional cells. The corresponding mesh sizes were normalized using the medium mesh as reference:

$$
h_c=\sqrt{\frac{N_m}{N_c}}, \qquad h_m=1, \qquad h_f=\sqrt{\frac{N_m}{N_f}}
$$

The resulting characteristic mesh sizes were 1.3729, 1.0000 and 0.6002 for the coarse, medium and fine meshes, respectively.

For each simulation, the mean aerodynamic forces were extracted. The lift and drag coefficients were then calculated using the same reference conditions for all three meshes.

![gci_lift.png](images/gci_lift.png)
![gci_drag.png](images/gci_drag.png)

The results show that the lift coefficient varies from $0.8275$ on the coarse mesh to $0.8624$ on the medium mesh, before decreasing to $0.7266$ on the fine mesh. Similarly, the drag coefficient decreases from $0.0392$ to $0.0324$ between the coarse and medium meshes, but increases to $0.0486$ on the fine mesh.

Richardson extrapolation and the Grid Convergence Index were used to estimate the remaining discretization uncertainty. The apparent orders of convergence were $2.104$ for the lift coefficient and $1.363$ for the drag coefficient. The fine-grid GCI values were 12.12% for lift and 41.42% for drag.

These results indicate that neither coefficient has reached a clearly mesh-independent value. The non-monotonic evolution of the coefficients, together with the asymptotic ratios of $6.67$ for lift and $1.70$ for drag, suggests that the solutions are not yet within a reliable asymptotic convergence range. The drag coefficient is particularly sensitive to mesh resolution.

Therefore, the finest mesh is retained as the most refined available configuration, but its aerodynamic coefficients should still be considered subject to significant discretization uncertainty. A further refinement study would be required to establish grid independence, especially for drag. Given the time available, the present GCI analysis is used to quantify this limitation rather than to pursue additional mesh refinements.

### 3.5 3D Fan simulation

### CAD description

The 3D rotor geometry was developed following the methodology presented in the C4 course assignment. The blade geometry was generated using five radial airfoil sections, from hub to tip, based on the NACA 65 profiles designed and analysed in D4. Each section has its own chord, camber and stagger angle, determined from the local aerodynamic conditions.

The local blade stagger angle is calculated as:

$$
\xi_i = \beta_{1,i} - \alpha_{\mathrm{design},i}
$$

| Section | Radius $r$ (m) | Chord $l$ (mm) | $\beta_1$ (°) | $\alpha_{\mathrm{design}}$ (°) | Stagger $\xi$ (°) |
|:---:|---:|---:|---:|---:|---:|
| r0 | 0.064 | 42 | 77.69 | 7.03 | **70.66** |
| r3 | 0.107 | 28 | 76.24 | 8.72 | **67.52** |
| r5 | 0.135 | 29 | 72.21 | 6.98 | **65.23** |
| r7 | 0.164 | 36 | 69.43 | 5.02 | **64.41** |
| r9 | 0.193 | 45 | 67.49 | 3.81 | **63.68** |

The five airfoil sections were imported into the CAD environment and positioned at their corresponding radial locations. A loft operation was then used to connect the sections and generate the three-dimensional blade geometry. The resulting blade was then replicated using a circular pattern to obtain the eight-blade rotor.

![blades.png](images/blades.png)

The central hub was designed to support the blades. Its main dimensions and axial extension were inspired by the commercial SPAL fan geometry, in particular the hub diameter and the rear extension required for motor mounting.

![sketch.png](images/sketch.png)

The fluid domain was created following the C4 methodology and adapted to the selected suction configuration, with the fan positioned downstream of the radiator.
It consists of three main regions:
- **Upstream plenum:** a large-volume region allowing the incoming flow to develop before reaching the rotor. It has a length of 0.55 m and a height of 0.70 m.
- **Rotating region:** a cylindrical fluid volume surrounding the rotor, with an axial width of 0.03 m and a radius of 0.193 m. It is defined separately in SimScale and modelled using the Multiple Reference Frame (MRF) approach.
- **Downstream duct:** a narrower passage guiding the flow after the rotor. It has a length of 0.60 m and a height of 0.196 m.

This fluid volume will be used to define the computational domain for the 3D CFD simulation.

![fanCAD.png](images/fanCAD.png)


### Mesh description

The computational domain was meshed using SimScale, resulting in a hybrid mesh of 465,433 cells and 119,384 nodes. The mesh consists mainly of tetrahedral elements, with additional prismatic layers for near-wall resolution.

The maximum non-orthogonality reaches 85.5° so three non-orthogonal correctors are used in the solver to improve numerical stability and compensate for non-orthogonal mesh effects.

The mesh quality will be further assessed through solver convergence and wall $y^+$ values.

![meshfan.png](images/meshfan.png)

### Boundary conditions

Air is defined as the working fluid. The rotor is modelled using a rotating reference frame (MRF), with a rotational speed of 1500 rpm. 
The objective of the simulations is to determine the fan volumetric flow rate and obtain its characteristic curve. A pressure driven configuration is adopted : the inlet total pressure is set to 0 Pa (gauge), while the outlet static pressure is progressively increased from 0 to 250 Pa. For each outlet pressure, the resulting volumetric flow rate is recorded.
A cylindrical rotating region surrounding the rotor rotates at 1500 rpm using the Multiple Reference Frame (MRF) approach. The surrounding plenum and duct remain stationary. The SST $k\text{-}\omega$ turbulence model is used.
The boundary conditions are summarized below:

| Boundary | Type | Condition |
|---|---|---|
| Inlet | Total pressure inlet | 0 Pa (gauge) |
| Outlet | Static pressure outlet | 0, 50, 100, 150, 200 and 250 Pa (gauge) |
| Hub | wall | No-slip |
| Blades | wall | No-slip |
| Shroud | wall | No-slip |
| Plenum | wall | No-slip |
| Cylinder | MRF rotating zone | 1500 rpm |

For each operating point, the volumetric flow rate Q is extracted. These results are then used to construct the fan characteristic curve, relating the pressure rise to the flow rate.

### Simulation results

#### 1. Convergence

![residuals.png](images/residuals.png)

The residuals progressively decrease and stabilize around $10^{-4}$ for most variables, indicating satisfactory numerical convergence. Overall, the solution shows good convergence.

#### 2. Near-wall mesh assessment

The near-wall mesh resolution was assessed using the dimensionless wall distance $y^+$ at the free-delivery operating point. The obtained average value is 3.24, while the maximum reaches 42.04.

Most of the blade surfaces exhibit relatively low $y^+\$ values, which is suitable for the SST $k\text{-}\omega$ turbulence model. However, some localized regions present higher values, indicating that the boundary layer is not uniformly resolved across the entire rotor surface.

Overall, the results suggest a reasonably fine near-wall mesh.

![yplusfan.png](images/yplusfan.png)

#### 3. Velocity Field at free-delivery operating point

The velocity magnitude field shows an acceleration of the flow through the rotor. Downstream of the rotor, a low-velocity wake develops behind the hub, surrounded by regions of higher velocity. This wake is associated with aerodynamic losses and flow mixing. The velocity distribution highlights the non-uniformity of the flow downstream of the fan.

![velocityfan.png](images/velocityfan.png)


#### 4. Performance curves

To characterize the fan performance, several CFD simulations were performed at a constant rotational speed of 1500 rpm. The outlet static pressure was progressively varied using the following values: 0, 20, 30, 40, 50, 70, 90, 100 and 110 Pa. For each operating point, the corresponding flow rate, total pressure rise and rotor torque were extracted from SimScale.

The Python code provided with the course was completed and adapted to process the simulation results and generate the fan performance curves.

The main quantities were calculated as follows:

**Volumetric flow rate:**

$$
Q = \overline{c_x} A_2
$$

where $\overline{c_x}$ is the average axial velocity at the outlet and $A_2$ is the annular outlet area.

**Total pressure rise:**

$$
\Delta p_0 = \overline{p_{0,2}}-\overline{p_{0,1}}
$$

**Mechanical power:**

$$
P_m = |M_x|\omega
\qquad \text{with} \qquad
\omega = \frac{2\pi N}{60}
$$

where $M_x$ is the torque around the fan rotation axis.

**Overall efficiency:**

$$
\eta = \frac{Q\Delta p_0}{P_m}
$$

The results obtained for the nine operating points are summarized in the following table.

| Outlet static pressure (Pa) | Flow rate (m³/s) | Total pressure rise (Pa) | Torque (N·m) | Mechanical power (W) | Efficiency (%) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.8167 | 34.33 | -0.4572 | 71.82 | 39.04 |
| 20 | 0.7177 | 49.19 | -0.4980 | 78.22 | 45.13 |
| 30 | 0.6491 | 55.95 | -0.5072 | 79.66 | **45.59** |
| 40 | 0.5270 | 59.39 | -0.4804 | 75.46 | 41.48 |
| 50 | 0.4116 | 64.66 | -0.4781 | 75.10 | 35.44 |
| 70 | 0.2889 | 81.09 | -0.5066 | 79.58 | 29.44 |
| 90 | 0.1824 | 97.70 | -0.5335 | 83.80 | 21.27 |
| 100 | 0.1186 | 105.45 | -0.5444 | 85.51 | 14.62 |
| 110 | 0.0780 | 112.92 | -0.5627 | 88.39 | 9.97 |


The results were then used to plot the pressure-flow, mechanical power-flow and efficiency-flow characteristic curves. 

![performancecurve.png](images/performancecurve.png)

The total pressure rise increases as the volumetric flow rate decreases. This behaviour is consistent with the expected characteristics of an axial fan operating against increasing outlet resistance.

The static pressure rise can also be estimated from the difference between the average outlet and inlet static pressures. Since the inlet static pressure remains close to zero (-0.01 Pa), the static pressure rise is approximately equal to the imposed outlet pressure.

The mechanical power varies between approximately 71.8 W and 88.4 W. It does not follow a strictly monotonic trend, reaching a local maximum around intermediate flow rates before decreasing and increasing again. This variation reflects changes in the aerodynamic torque acting on the rotor.

The efficiency reaches its highest value of approximately 45.6% at a flow rate of 0.649 m³/s, corresponding to an outlet static pressure of 30 Pa. This operating point is identified as the Best Efficiency Point (BEP) among the nine simulated cases.

Beyond this point, the efficiency decreases as the flow rate is reduced. At higher flow rates, the efficiency is also slightly lower, indicating that the fan operates most efficiently within an intermediate flow-rate range.

Overall, the results provide the preliminary performance characteristics of the designed axial fan and identify its best-efficiency operating region.


### 3.6 Comparison with the commercial SPAL fan

The designed fan was compared with the commercial SPAL VA18-AP71/LL-59A fan using the manufacturer's performance data in the suction configuration. This corresponds to a puller installation, where the fan is positioned behind the radiator and draws air through it.

The static pressure-flow characteristic of the commercial fan was plotted together with the CFD results to compare their aerodynamic performance.

![comparaisonSPAL.png](images/comparaisonSPAL.png)

The comparison highlights a significant difference between the two fans. At the reference operating point of 0.789 m³/s and 73.5 Pa, the CFD design achieves only approximately 0.27 m³/s at the same static pressure. Although the free-delivery flow rate is relatively close to the SPAL reference, the designed fan does not generate sufficient static pressure to reproduce its nominal performance.
But the commercial fan was used as a reference to establish the design specifications and assess the order of magnitude of the expected performance. 
The objective was to develop an original axial fan design using the aerodynamic design rather than reproduce the commercial geometry exactly. 
Therefore, the comparison mainly highlights the remaining performance gap and provides useful guidance for further design improvements.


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

The measurement chain follows the standard logical flow: physical sensor → analogue transducer → data acquisition (DAQ) system → post-processing and error analysis.

The instruments proposed for each physical quantity, together with their technical specifications and the rationale for their selection, are listed in Table 2.

| Physical quantity | Proposed device | Specifications and installation | Rationale / checks |
|---|---|---|---|
| Volumetric flow rate, $Q$ | Bellmouth inlet nozzle, 350 mm throat | At the plenum intake; $C_d \approx 0.98$ (assumed) | Low pressure loss; $Q$ is obtained from the throat pressure differential |
| Flow differential pressure, $\Delta p_Q$ (DPT #1) | [WIKA A2G-50](https://www.wika.com/media/Data-sheets/Pressure/Pressure-sensors/ds_pe8802_en_co.pdf), analogue variant 1 | Ambient to bellmouth throat; 0–10 V; initially 0–250 Pa | 250 Pa corresponds to $Q \approx 0.98$ m³/s (ρ = 1.2 kg/m³); use 0–500 Pa for higher flow rates (up to ≈1.39 m³/s) |
| Fan differential pressure, $\Delta p_s$ (DPT #2) | WIKA A2G-50, analogue variant 1 | Between upstream and downstream static taps; 0–10 V; provisionally 0–250 Pa | Check peak and sign over the full gate sweep; total pressure rise (≈100 Pa, preliminary) is calculated, not measured directly |
| Static pressure | Wall static taps | Normal to the wall, burr-free, $d \le 1.5$ mm, $L/d \ge 1.5$ | Limits flow disturbance at the hole |
| Barometric pressure, $P_a$ | [Vaisala PTB110](https://docs.vaisala.com/api/khub/documents/1Y1omF5yuNgz35TAIYUPJg/content) | 600–1100 hPa absolute; 0–5 V; in the test room, away from intake and discharge jet | Needed for air density |
| Air temperature, $T_a$ | [WIKA TR40](https://www.wika.com/media/Data-sheets/Temperature/Resistance-thermometers/ds_te6040_en_co.pdf), Pt100 Class AA, 4-wire | In the incoming air upstream of the bellmouth, clear of walls | Probe tolerance ±0.134 °C at 20 °C; accuracy of the full chain still to be verified |
| Rotational speed, $N$ | [Monarch ROS-W](https://monarchinstrument.com/product/ros-remote-optical-led-sensor/) optical LED sensor | One reflective mark on the hub; 1 pulse/rev (25 Hz at 1500 rpm) | Non-contact, adds no load to the shaft |
| Torque, $M$ | [HBK T22](https://www.hbkworld.com/en/products/transducers/torque/rotating/t22), 2 or 5 N·m | Between motor and fan shaft, with suitable couplings; ±10 V | Only if the shaft is accessible; select rating from peak torque, including start-up. Without it, shaft power and efficiency cannot be determined |
| Data acquisition | [NI cDAQ-9174](https://www.ni.com/en-gb/shop/model/cdaq-9174.html) | [NI-9205](https://www.ni.com/docs/en-US/bundle/ni-9205-specs/page/specs.html): 3 voltage channels (4 with torque); [NI-9217](https://www.ni.com/en/shop/hardware/temperature/model-ni-9217): Pt100; [NI-9401](https://www.ni.com/en/support/documentation/supplemental/18/cdaq-module-support-for-accessing-on-board-counters.html): speed pulses | Data processed in Python; external sensor supplies required; check ROS-W output against 5 V TTL input |

*Table 2. Proposed instrumentation*

### 4.3 Application of ISO 5801:2019 to the Axial Fan

#### 4.3.1 Test Rig Layout: Plenum Chamber Configuration

For a low-pressure, high-flow axial fan, the most suitable standardised configuration according to ISO 5801:2019 is the plenum-chamber test rig on the inlet side (Installation Category A or C). The layout is shown schematically in Figure 2.


Ambient → Bellmouth → Plenum chamber    → Fan under test → Blast gate  → Exhaust
                      (honeycomb grid)    (axial fan unit)   (throttle)

![figure3_test_bench_iso5801_v3.png](images/figure3_test_bench_iso5801_v3.png)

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

## 4.4 Errors Identification and Propagation

### 4.4.1 Basis and status of the nominal point

The uncertainty analysis is evaluated at the nominal point of Sections 1.2 and 2.1:

- Flow rate Q = 0.789 m³/s
- Static pressure Δp_s = 73.5 Pa
- Total pressure Δp_0 ≈ 100 Pa (preliminary estimate)
- Reference speed N₀ = 1500 rpm
- Tip / hub diameters 385 / 128 mm

Where instrument specifications are unknown, uncertainties are kept symbolic. No accuracy values are assumed.

**Method** Each input has a standard uncertainty u(x) that combines:

- **Type A:** repeatability, s/√n from n repeated readings.
- **Type B:** calibration, resolution (step q gives q/√12, rectangular), drift and installation effects.

Inputs are assumed uncorrelated unless stated. The propagation is first-order: the uncertainty of a result is the quadrature sum of each input uncertainty multiplied by its sensitivity coefficient. The Type B distributions and the coverage factor are to be confirmed against E2.

### 4.4.2 Uncertainty budget

| Input | Type A (repeatability) | Type B: calibration | Type B: resolution | Type B: drift | Installation effects | Notes at nominal point |
|---|---|---|---|---|---|---|
| Barometric pressure P_a (Pa) | s/√n | u_cal (TBD) | q/√12 | TBD | Barometer room vs. air at bellmouth inlet | Enters only via ρ: 1 Pa gives ≈ 1.2×10⁻⁵ kg/m³ |
| Air temperature T_a (K) | s/√n | u_cal (TBD, Pt100) | q/√12 | TBD | Sensor position in intake stream, stratification, motor radiation | T_K = T_°C + 273.15; 1 K gives ≈ 4.1×10⁻³ kg/m³ |
| Nozzle pressure Δp_n (Pa), ambient to throat taps | s/√n | u_cal (TBD) | q/√12 | TBD (zero drift) | Throat taps (burrs, d < 1.5 mm, L/d < 1.5), tubing leaks, draughts at the reference | Δp_n ≈ 142 Pa; 1 Pa gives ≈ 0.31 % in Q (≈ 0.77 % at 17 Pa) |
| Fan pressure channel Δp_f (Pa), plane 1 to plane 2 taps | s/√n | u_cal (TBD) | q/√12 | TBD (zero drift) | Plenum wall taps, plenum leaks, ambient reference | Separate transducer and taps from Δp_n |
| Rotational speed N (rpm) | s/√n | u_cal (TBD) | q/√12 (pulses/rev, gate time) | TBD | Alignment of optical head or encoder | ω = 2πN/60 = 157.08 rad/s at 1500 rpm; u_ω/ω = u_N/N |
| Shaft torque M (N·m) | s/√n | u_cal (TBD) | q/√12 | TBD (zero and thermal) | Coupling misalignment, bearing friction and windage (tare); access TBD | Ideal lower bound M ≥ P_air/ω ≈ 0.51 N·m |
| Nozzle throat diameter D_n (m) | Spread over positions and angles | u_cal (TBD) | q/√12 | Negligible if thermally stable | Out-of-round throat, surface finish | Nominal 350 mm; 1 mm gives ≈ 0.8 % in Q |
| Discharge coefficient C_d | Not measured (assumed value) | u_Cd (TBD: calibration or literature) | – | – | Upstream disturbances, bellmouth contour, leaks bypassing the nozzle | Assumed 0.98; Reynolds dependence unchecked (Re_throat ≈ 2.7×10⁵) |
| DAQ (all electrical channels) | Noise: s/√n | Gain and offset error (TBD) | LSB/√12 | Reference drift (TBD) | Shunt tolerance (4–20 mA), cabling pickup, shared references that may correlate channels | Add once per channel unless the datasheet already includes it |

Two installation effects are carried through the propagation:

- **Plenum leakage:** Q_fan = Q_n + Q_leak, so leaks bias the nozzle flow low. It enters as a one-sided correction with uncertainty u_leak, measured by the leak check of Section 4.5.5.
- **Pressure taps:** each tap set adds its own installation term to its own channel.

### 4.4.3 First-order propagation

**Density and viscosity.** T_a in kelvin for density and in °C for the viscosity correlation:

$$\rho = \frac{P_a}{R\,T_a}, \qquad \mu = (17.1 + 0.048\,T_{°C})\times10^{-6}$$

The relative uncertainty of ρ is the quadrature sum of u(P_a)/P_a and u(T_a)/T_a. At about 20 °C, u_μ/μ ≈ 0.27 % per kelvin of u_T. The viscosity enters only the Reynolds-number check.

**Volumetric flow** (A_n = πD_n²/4):

$$Q = C_d A_n \sqrt{\frac{2\Delta p_n}{\rho}}$$

Relative contributions to u_Q/Q: u_Cd/C_d, 2·u_D/D_n, ½·u_Δpn/Δp_n, ½·u_ρ/ρ, and u_leak/Q, combined in quadrature. A compressibility correction of order 0.06 % at 161 Pa is to be included or bounded.

**Fan total pressure.** If p_s2 ≈ p_a at the fan outlet and p_t1 ≈ p_1 in the plenum (Section 4.5.2), Δp_0 ≈ Δp_f + T. Under those conditions, the dynamic term, with c₂ = Q/A₂, is independent of ρ:

$$T = \tfrac12\rho c_2^2 = C_d^2\left(\frac{A_n}{A_2}\right)^2\Delta p_n \approx 27.6\ \text{Pa}\ \ (A_2 = \text{tip disc})$$

Writing T this way avoids counting the shared inputs (ρ, C_d, D_n, Δp_n) twice. u(Δp_0) combines u(Δp_f) with u(T), where u(T)/T collects 2·u_Cd/C_d, 4·u_D/D_n, 2·u_A2/A₂ and u_Δpn/Δp_n.

**Shaft power.** Computed as torque × angular speed only, never from electrical power:

$$P_m = M\omega, \qquad \frac{u_{P_m}}{P_m} = \sqrt{\left(\frac{u_M}{M}\right)^2 + \left(\frac{u_N}{N}\right)^2}$$

If torque cannot be measured, P_m and η are not reported. Report the Q curve and, where Δp_0 can be determined, the Δp_0 curve (air power Q·Δp_0 ≈ 79.8 W in the nominal example).

**Efficiency.** η = Δp_0·Q/(M·ω). For the nominal pressure approximation above, differentiating with respect to the independent inputs gives the sensitivity coefficients below, with f = T/Δp_0 ≈ 0.27. These multiply the relative uncertainty of each input before the quadrature sum, so shared inputs are not double-counted.

| Input | Coefficient on u_x/x | At nominal |
|---|---:|---:|
| Δp_f | Δp_f/Δp_0 = 1 − f | 0.73 |
| Δp_n | f + ½ | 0.77 |
| C_d | 2f + 1 | 1.55 |
| D_n | 4f + 2 | 3.09 |
| A₂ | 2f | 0.55 |
| ρ | ½ | 0.50 |
| M | 1 | 1.00 |
| N | 1 | 1.00 |

The nozzle geometry and C_d dominate unless the transmitters are poor. Leakage adds u_leak/Q as a further term.

**Speed correction to N₀.** Eqs. (9)–(12) are applied to the propagated quantities, with N₀ a fixed setpoint (u_N0 = 0):

| Corrected quantity | Scaling | Added term from N |
|---|---|---|
| Q₀ | × (N₀/N)¹ | u_N/N |
| Δp_0,0 | × (N₀/N)² | 2·u_N/N |
| P_m,0 | × (N₀/N)³ | **net exponent 2**, so 2·u_N/N |
| η₀ | invariant | sensitivity to N stays −1 |

The power exponent is net 2 because P_m = Mω already contains N. Propagating u_Pm and then multiplying by 3 would double-count u_N.

## 4.5 Design of Test Bench and User's Guide

### 4.5.1 Layout and dimensions (preliminary)

![Test_bench_onshape.png](images/Test_bench_onshape.png)

Flow path: ambient → bellmouth → inlet plenum with honeycomb → fan → blast gate → atmosphere. "TBD" marks unconfirmed values.

The outlet duct discharges to the atmosphere. As the blast gate is progressively closed, the flow resistance increases, shifting the fan operating point and allowing measurements at different flow rates.


Derived quantities at the nominal point:

- Plenum-to-fan-disc area ratio = 1.21 / 0.1164 ≈ 10.4:1 (marginal against the "greater than 10:1" criterion in Section 4.3.1)
- Plenum-to-nozzle area ratio ≈ 12.6:1
- Mean plenum velocity ≈ 0.65 m/s (dynamic pressure ≈ 0.26 Pa)
- Axial velocity at the fan annulus ≈ 7.62 m/s
- Throat velocity ≈ 8.4 m/s

### 4.5.2 Pressure tap planes, references and pressure relations

| Plane | Location | Measures |
|---|---|---|
| 0 | Ambient, outside the rig | Reference for both transducers; P_a and T_a. All gauge pressures are relative to p_a |
| N | Nozzle throat, wall static taps | Δp_n = p_a − p_N, giving Q |
| 1 | Plenum wall, downstream of the honeycomb, near the fan, low-velocity region | Δp_f = p_a − p_1; dynamic pressure negligible, so p_t1 ≈ p_1 |
| 2 | Fan outlet, upstream of blast gate | p_s2 is not assumed equal to p_a across the sweep |

**Outlet area A₂ (TBD):** either the full tip disc, 0.1164 m² (c₂ = 6.78 m/s, ½ρc₂² = 27.6 Pa), or the annulus, 0.1036 m² (c₂ = 7.62 m/s, ½ρc₂² = 34.8 Pa).

The outlet duct discharges to the atmosphere, but this does not fix the static pressure at the fan outlet upstream of the blast gate. The ambient-to-plenum channel Δp_f does not by itself give the fan static pressure. For illustration only, if p_s2 ≈ p_a and p_t1 ≈ p_1, then p_t2 ≈ ½ρc₂² (gauge), Δp_s ≈ Δp_f, and

$$\Delta p_0 = \Delta p_s + \tfrac12\rho c_2^2$$

consistent with Eq. (3). In this conditional nominal example: 73.5 + 27.6 = 101.1 Pa (disc) or 73.5 + 34.8 = 108.3 Pa (annulus). Both are close to the ~100 Pa preliminary estimate, but the SPAL static-pressure convention and test configuration are unverified.

Tap construction follows Section 4.2 (small diameter, burr-free, normal to the wall).


### 4.5.3 User's guide (short)

1. **Mount and guard.** Fit the fan to the plenum wall opening and secure the connections. Fit inlet and outlet guards (tip speed ≈ 30.2 m/s at 1500 rpm). Lock out the 12 V supply, with an emergency stop and a cleared test area.
2. **Leak check.** Blank the throat, depress the plenum to the test envelope and check pressure hold. Trace leaks with a smoke pencil and seal them. The acceptance leak level is TBD and is recorded as u_leak.
3. **Zero and calibrate.** Fan off and doors closed, open both ports of each transmitter to the same ambient reference and log offsets after thermal settling. Check the Pt100, tachometer and torque zero (and calibration, if available). Measure D_n at several positions. Record P_a and T_a.
4. **Vary load within safe limits.** Run at N₀ = 1500 rpm after warm-up. Adjust the blast gate through the planned points, keeping every reading below transmitter full scale and motor limits (TBD). Avoid prolonged operation near blocked conditions. The number of points is a team choice (TBD).
5. **Log stable repeat readings.** At each point, wait for N and the pressures to stabilise (threshold TBD), then log n repeats of P_a, T_a, Δp_n, Δp_f, N and M (n and sampling rate TBD). Repeat the sweep in both directions to check hysteresis.
6. **Process.** Compute ρ, μ, Q, Δp_0, ω, P_m and η where the required measurements are available, then rescale to N₀ with Eqs. (9)–(12). Use the pressure approximation in Section 4.5.2 only where its assumptions are verified. Propagate uncertainties as in Section 4.4 and plot the curves with bars. Check the throat Reynolds number against the assumed C_d.

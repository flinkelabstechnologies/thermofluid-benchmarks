# Technical Brief 03 — RWE Niederaussem Unit K (`BoA`): Cold End vs. Ultra-Supercritical Steam

[![Web Article](https://img.shields.io/badge/Full_Article-flinkelabstechnologies.github.io-0f4c81)](https://flinkelabstechnologies.github.io/articles/niederaussem-boa-cold-end-vs-usc/)
[![Google Play](https://img.shields.io/badge/Android-Flinke_Thermofluid_Studio_v1.0.0-141414)](https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid)

Documentation, mathematical formulations, and reproducible live verification tables for **Technical Brief 03** published by **Flinke Labs Technologies**. This directory contains **documentation and benchmark figures only (0% application source code)**.

![Technical Brief 03 overview comparing Niederaussem Unit K BoA cold-end efficiency gains against ultra-supercritical steam parameters](./img/fig01-niederaussem-boa-overview.png)

---

## 1. Plant Reference Data (`Henderson, OECD/IEA, 2007`, Tables 4–6, pp. 50–62 & 143–147)

Site: RWE Power Niederaussem Unit K (`BoA`), commissioned 2002, elevation `z ≈ 100 m` (`p_atm = 100.13 kPa`), lignite (`53.3%` moisture, `6%` ash, `10.5 MJ/kg` LHV / `12.24 MJ/kg` HHV), `1,012 MWe` gross, `965 MWso` net, `48 MWe` auxiliary demand (turbine-driven boiler feed pump), `43.2%` net LHV (`37.0%` HHV), `200 m` natural-draught cooling tower (integrated FGD stack).

| Engineering Subsystem | 1974 Baseline (`600 MWe`) | `BoA` Unit K (`965 MWso`) | Net Gain [%-pts LHV] |
| :--- | :--- | :--- | :---: |
| LP turbine & annulus | Legacy blading, smaller exhaust area | 3D blading, `6 × 12.5 m²` (`75.0 m²`) | `+1.7` |
| Condenser vacuum | `6.7 kPa` (single shell) | `2.8 / 3.4 kPa` dual-pressure (`14.7 °C` CW in) | `+1.4` |
| Steam conditions | `17.1 MPa / 525 °C` (RH `3.07 MPa / 525 °C`) | `26.0 MPa / 580 °C` (RH `4.65 MPa / 600 °C`)* | `+1.3` |
| Auxiliary own power | Baseline unit demand | Reduced parasitic load (`48 MWe`, T-BFP) | `+1.3` |
| Feedwater heating | Lower final feedwater temperature | 10-stage extraction train to `295 °C` | `+1.1` |
| Flue-gas heat recovery | No bypass economiser recovery | Flue-gas heat recovery down to `100 °C` | `+0.9` |
| **Total net LHV efficiency** | **`35.5%` LHV** | **`43.2%` LHV (`37.0%` HHV)** | **`+7.7`** |

*Primary source errata reconciled: Table 6 prints exhaust area in `m³` instead of `m²`; p. 60 prints `3.6 kPa` where Table 6 specifies `3.4 kPa`; Table 5 lists `27.5 MPa` main steam pressure versus `26.0 MPa` in Table 6 (`+0.083 %-pts` ideal sensitivity, evaluated as corner `C5`).*

---

## 2. Governing Equations

### Ideal Cycle Efficiency & Equivalent Carnot Ratio (`MOD-03 Mode F`, `ISO 10628-2`)

$$\eta_{\text{id}} = \frac{w_{\text{HP}} + w_{\text{IP/LP}} - w_{\text{BFP}}}{q_{\text{in}}}, \qquad \eta_{\text{Carnot}} = 1 - \frac{T_c}{\bar{T}_{\text{in}}}$$

### LP Exhaust Axial Velocity & Kinetic Leaving Loss (`MOD-01`)

$$c_{\text{ax}} = \frac{\dot{m}\, v_2}{A_{\text{ann}}}, \qquad \Delta h_{\text{leave}} = \frac{c_{\text{ax}}^2}{2}$$

*(Units: $c_{\text{ax}}$ in $\text{m/s}$, $\Delta h_{\text{leave}}$ in $\text{J/kg}$; divide by $1{,}000$ for $\text{kJ/kg}$.)*

### Surface Condenser Terminal Differences & Cooling-Tower Merkel Integral

$$\text{TTD} = T_{\text{sat}} - T_{\text{cw,out}}, \qquad \Delta T_{\text{lm}} = \frac{\text{ITD} - \text{TTD}}{\ln(\text{ITD}/\text{TTD})}$$

$$\frac{KaV}{L} = \frac{\Delta h_w}{4} \sum_{\xi \in \{0.1, 0.4, 0.6, 0.9\}} \frac{1}{h_{\text{sat}}(T_{w,\xi}) - h_{a,\xi}}$$

---

## 3. Reproducible Live Verification Matrix (`Flinke Thermofluid Studio v1.0.0`)

### 3.1 `MOD-03 Mode F` Factorial Matrix (`ISO 10628-2`, `p_ext = 8.0 bar`, `XC-101 x = 0`, 3 Newton iters, `0.0000%` closure)

| Corner | Steam Conditions [`bar / °C`] | `p_c` [`kPa`] | Live `η_id` [`%`] | Oracle `η_id` [`%`] | `w_net` [`kJ/kg`] | `w_BFP,id` [`kJ/kg`] |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `C1` (1974 base) | `171 / 525 / 30.7 / 525` | `6.7` | `47.46` | `47.463` | `1,535.2` | `18.09` |
| `C2` (Sub + vac) | `171 / 525 / 30.7 / 525` | `3.1` | `49.34` | `49.345` | `1,596.1` | `18.09` |
| `C3` (USC + 6.7) | `260 / 580 / 46.5 / 600` | `6.7` | `50.06` | `50.059` | `1,703.6` | `27.90` |
| **`C4` (BoA-T6 mean)** | **`260 / 580 / 46.5 / 600`** | **`3.1`** | **`51.85`** | **`51.848`** | **`1,764.4`** | **`27.90`** |
| `C4a` (Cold shell) | `260 / 580 / 46.5 / 600` | `2.8` | `52.07` | `52.070` | `1,772.0` | `27.90` |
| `C4b` (Warm shell) | `260 / 580 / 46.5 / 600` | `3.4` | `51.64` | `51.643` | `1,757.5` | `27.90` |
| `C5` (Table 5 check) | `275 / 580 / 46.5 / 600` | `3.1` | `51.93` | `51.931` | `1,770.3` | `29.55` |

- Ideal deltas: steam upgrade `C1 → C3` adds `+2.596 %-pts` (`ΔT̄_in = +32.03 K`); vacuum `C3 → C4` adds `+1.789 %-pts` (`ΔT_c = −13.56 K`; `+1.881 %-pts` on `C1 → C2`; combined `+4.384 %-pts`, `T̄_in/T_c = 2.18×`).
- Real boiler feed-pump work (`8 → 195 bar` vs. `8 → 305 bar`, `η = 0.83`): `+14.59 kJ/kg` (`24.99 → 39.58 kJ/kg`); ideal `w_BFP` delta: `+9.81 kJ/kg`.
- `MOD-03 Mode A` (`260 / 580 / 47 / 600 @ 0.030 bar`, `100 kg/s` basis): live `51.929%` vs. oracle `51.929%` (`Δ ≤ 0.001%`).

![MOD-03 Mode F ISO 10628-2 flowsheet CAD schematic beside the seven-corner factorial efficiency matrix](./img/fig02-modef-cad-factorial.png)

### 3.2 `MOD-01` LP Turbine (`8.0 bar / 341.76 °C`, `450 kg/s`, `η_dry = 0.90`, `η_mg = 0.985`, `p_cross = 0.932 bar`)

| `p_2` [`kPa`] | Live `P_gen` [`MW`] | `x_2` | `v_2` [`m³/kg`] | `c_ax` `75 m²` [`m/s`] | `Δh_leave` `75 m²` [`kJ/kg`] | `Δh_leave` `45 m²` [`kJ/kg`] |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `2.33` (Winter) | `383.4` | `0.8950` | `51.89` | `311.3` | `48.5` | `134.6` |
| `2.80` (Cold shell) | `375.8` | `0.8995` | `43.84` | `263.0` | `34.6` | `96.1` |
| **`3.10` (BoA mean)** | **`371.5`** | **`0.9021`** | **`39.93`** | **`239.6`** | **`28.7`** | **`79.7`** |
| `3.40` (Warm shell) | `367.5` | `0.9044` | `36.69` | `220.1` | `24.2` | `67.3` |
| `5.46` (Peak summer) | `346.6` | `0.9171` | `23.79` | `142.8` | `10.2` | `28.3` |
| `6.70` (1974 base) | `337.1` | `0.9228` | `19.74` | `118.5` | `7.0` | `19.5` |

- At `3.10 kPa`, expanding annulus area from `45 m²` (`399.3 m/s`, `Ma_eq ≈ 1.08`) to `75.0 m²` (`239.6 m/s`) reduces kinetic leaving loss by `51.0 kJ/kg` (`−64.0%`).
- Seasonal delta on `75.0 m²` (`2.33` minus `5.46 kPa`), net of leaving loss: `+36.85 MW − 16.96 MW = +19.9 MWe`.
- Maximum live-versus-oracle LP turbine residual: `0.0715%` (at `6.7 kPa`).

### 3.3 `MOD-01` Surface Condenser (`HEI 2629`, 11th Ed., 2012) & `MOD-02 B5` CTI Tower (`ASME PTC 23`)

| Subsystem / Case | Key Input Conditions | Live App (`v1.0.0`) | Independent Oracle | Max Gap |
| :--- | :--- | :--- | :--- | :---: |
| **Condenser (Single)** | `3.1 kPa`, `14.7 → 22.9 °C`, `450 kg/s` | `991.6 MW`, `TTD = 1.727 K`, `UA = 211.5 MW/K`, HEI `< 2.800 K` advisory | `991.6 MW`, `TTD = 1.727 K`, `ṁ_cw = 28,891.5 kg/s` | `0.012%` |
| **Condenser (Dual Cold)** | `2.8 kPa`, `14.7 → 18.8 °C`, `225 kg/s` | `495.2 MW`, `TTD = 4.136 K`, `UA = 83.2 MW/K`, pass | `495.2 MW`, `TTD = 4.136 K`, `UA = 83.2 MW/K` | `0.012%` |
| **Condenser (Dual Warm)** | `3.4 kPa`, `18.8 → 22.9 °C`, `225 kg/s` | `496.3 MW`, `TTD = 3.282 K`, `UA = 98.1 MW/K`, pass | `496.3 MW`, `TTD = 3.282 K`, `UA = 98.1 MW/K` | `0.012%` |
| **CTI Tower (Design)** | `z = 100 m`, `10 °C / 80% RH`, `L/G = 0.80`, `CoC = 5` | `KaV/L = 2.291`, `T_wb = 8.278 °C`, `MU = 334.6 kg/s` | `KaV/L = 2.290`, `T_wb = 8.278 °C`, `MU = 334.6 kg/s` | `0.044%` |
| **CTI Tower (High L/G)** | `z = 100 m`, `10 °C / 80% RH`, `L/G = 1.20` | `KaV/L = 5.990`, `MU = 337.9 kg/s` | `KaV/L = 5.984`, `MU = 338.0 kg/s` | `0.1035%` |
| **CTI Tower (Pinch)** | `z = 100 m`, `12 °C / 75% RH`, `L/G = 1.20` | Live enthalpy-pinch alert (`h_a ≥ h_s`) | `min margin = −0.383 kJ/kg` | Match |

- Series dual-pressure total conductance: `ΣUA = 181.3 MW/K` (`−14.3%`, `−30.1 MW/K` vs. single shell at `~28,900 kg/s` series CW flow).
- Seasonal progression at fixed `KaV/L = 2.29`: Winter `2 °C / 85% RH` (`1.06 °C` wb, `10.02 °C` CW, `2.10 / 2.57 kPa`, mean `2.33`); Design `10 / 80` (`8.28`, `14.70`, `2.80 / 3.40`, `3.10`); Warm `25 / 55` (`18.66`, `22.01`, `4.31 / 5.17`, `4.74`); Peak `30 / 50` (`21.97`, `24.52`, `4.97 / 5.95`, `5.46`).

![Single-shell 3.1 kPa HEI 2629 pinch advisory versus series dual-pressure 2.8 / 3.4 kPa condenser shells](./img/fig03-dual-condenser-hei.png)

![Merkel psychrometric operating lines showing live enthalpy-pinch crossing at 12 °C / 75% RH and L/G = 1.20](./img/fig04-tower-merkel-pinch.png)

---

## 4. Scope Boundaries

1. Ideal `MOD-03 Mode F` thermal efficiency (`47.46%–52.07%`) is strictly separated from real plant sent-out LHV efficiency (`43.2%`).
2. Condenser steam flow (`450 kg/s`), crossover state (`8.0 bar / 341.76 °C`), site elevation (`100 m`), `CoC` (`5.0`), and seasonal RH profiles are representative inputs calibrated to published BoA figures.
3. Lignite drying kinetics, flue-gas stack buoyancy coupling, condenser tube fouling, and superheater creep metallurgy are outside the steady-state model boundary.

---

## 5. Primary References

1. Henderson, C. (2007). *Fossil Fuel-Fired Power Generation: Case Studies of Recently Constructed Coal- and Gas-Fired Power Plants*. OECD/IEA, pp. 50–62 & 143–147 (Tables 4–6, 23–25).
2. IAPWS R7-97 (2012). *Industrial Formulation 1997 for Water and Steam*.
3. HEI 2629 (2012). *Standards for Steam Surface Condensers*, 11th Ed., §4.1.2 (p. 14) & §4.6 (p. 26).
4. Bowman, C. F. & Bowman, E. G. (2022). *Heat Exchanger Design & Application for Power Plants*, p. 22.
5. aus der Wiesche, S. & Joos, F. (2018). *Handbook of Mechanical Engineering: Steam Turbines*, pp. 175–176.
6. ASME PTC 23-2003 & ASHRAE RP-1485 (2009). *Atmospheric Water Cooling Equipment* and *Real Moist-Air Properties*.
7. ISO 10628-2 (2012). *Diagrams for the Chemical and Petrochemical Industry — Graphical Symbols*.

---

**Non-Affiliation & Analytical Support Notice:** Flinke Labs Technologies has no affiliation with or endorsement by OECD/IEA, RWE Power, ASME, IAPWS, HEI, ISO, or ASHRAE. Flinke Thermofluid Studio is provided “AS IS” for analytical support and academic instruction only. Independent verification by a qualified professional engineer is mandatory prior to detailed design or safety-critical use. See [../../NOTICE.md](../../NOTICE.md).

# Technical Brief 02 — Majuba Power Station: Dry vs. Wet Cooling (`16.6 kPa` vs. `6.0 kPa`)

[![Web Article](https://img.shields.io/badge/Full_Article-flinkelabstechnologies.github.io-0f4c81)](https://flinkelabstechnologies.github.io/articles/majuba-dry-vs-wet-cooling-benchmark/)
[![Google Play](https://img.shields.io/badge/Android-Flinke_Thermofluid_Studio_v1.0.0-141414)](https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid)

Documentation, mathematical formulations, and reproducible live verification tables for **Technical Brief 02** published by **Flinke Labs Technologies**. This directory contains **documentation and benchmark figures only (0% application source code)**.

![Single-reheat T–s cycle overlay comparing Majuba wet cooling (6.0 kPa) against direct dry cooling (16.6 kPa)](./img/fig01-majuba-ts-overview.png)

---

## 1. Plant Reference Data (`Henderson, OECD/IEA, 2007`, pp. 110–120)

| Parameter | Units 1–3 (Direct Dry ACC) | Units 4–6 (Wet Cooling) | Difference (Dry − Wet) |
| :--- | :--- | :--- | :--- |
| Heat-rejection hardware | A-frame ACC, 48 forced-draught fans | 3 × 153 m natural-draught towers | — |
| Boiler exit steam | 17.2 MPa / 540 °C / 540 °C | 17.2 MPa / 540 °C / 540 °C | Matched |
| Turbine inlet steam | 16.1 MPa / 535 °C / 535 °C | 16.1 MPa / 535 °C / 535 °C | Matched |
| Feedwater heating | 3 LP + deaerator + 2 HP (248 °C) | 3 LP + deaerator + 2 HP (248 °C) | Matched |
| Condenser pressure (design) | 16.6 kPa (`T_sat` = 56.09 °C) | 6.0 kPa (`T_sat` = 36.16 °C) | +10.6 kPa (+19.93 K) |
| Gross output at MCR | 657 MW | 713 MW | −56 MW (−7.85%) |
| Total unit auxiliary load | 45 MW | 44 MW | +1 MW |
| Net sent-out output | 612 MW | 669 MW | −57 MW (−8.52%) |
| Design net efficiency (LHV) | ~35% | ~37% | −2 %-pts |
| Specific water consumption | ~0.4 L/kWh | ~2.5 L/kWh | ~84% reduction |
| Seasonal backpressure envelope | 13.4–41.5 kPa (620–657 MW) | 3.2–8.4 kPa (704–713 MW) | 37 MW vs. 9 MW span |

---

## 2. Governing Equations

### Ideal Single-Reheat Rankine Sensitivity (`IAPWS-IF97`)

$$w_{\text{net}} = (h_3 - h_4) + (h_5 - h_6) - (h_2 - h_1)$$

$$\eta_{\text{id}} = \frac{w_{\text{net}}}{(h_3 - h_2) + (h_5 - h_4)}$$

### Surface Condenser Terminal Differences (`HEI 2629`, 11th Ed., 2012)

$$\text{TTD} = T_{\text{sat}} - T_{\text{cw,out}}, \qquad \text{ITD} = T_{\text{sat}} - T_{\text{cw,in}}, \qquad \Delta T_{\text{lm}} = \frac{\text{ITD} - \text{TTD}}{\ln(\text{ITD}/\text{TTD})}$$

### Cooling-Tower Merkel Number (`ASME PTC 23-2003`, 4-Point Chebyshev)

$$\frac{KaV}{L} = \frac{\Delta h_w}{4} \sum_{\xi \in \{0.1, 0.4, 0.6, 0.9\}} \frac{1}{h_{\text{sat}}(T_{w,\xi}) - h_{a,\xi}}$$

---

## 3. Reproducible Live Verification Matrix (`Flinke Thermofluid Studio v1.0.0`)

| Subsystem / Case | Key Input Conditions | Live App (`v1.0.0`) | Independent Oracle | Max Gap |
| :--- | :--- | :--- | :--- | :---: |
| **`MOD-03` Reheat (`6-St`)** | `172 bar / 540 °C / 38 bar / 540 °C`, `0.060` vs. `0.165 bar` | `45.326%` vs. `42.825%` | `45.326%` vs. `42.825%` (`IAPWS-IF97`) | `0.0005 %-pts` |
| **`IF97` Turbine-Inlet Reheat** | `161 bar / 535 °C / 38 bar / 535 °C`, `6.0` vs. `16.6 kPa` | — *(slider step `0.005 bar`)* | `1,699.0 → 1,568.1 kJ/kg` (`−7.71%`, `−2.53 %-pts`) | — |
| **`MOD-01` LP Turbine (Wet)** | `38.0 bar / 535.0 °C → 0.060 bar`, `η_dry = 0.90`, `ṁ = 407.0 kg/s` | `465.667 MW`, `x₂ = 0.9170`, `V̇₂ = 8,858.5 m³/s` | `465.667 MW`, `x₂ = 0.9170`, `V̇₂ = 8,858.5 m³/s` | `0.0001%` |
| **`MOD-01` LP Turbine (Dry)** | `38.0 bar / 535.0 °C → 0.166 bar`, `η_dry = 0.90`, `ṁ = 407.0 kg/s` | `421.536 MW`, `x₂ = 0.9469`, `V̇₂ = 3,511.2 m³/s` | `421.536 MW`, `x₂ = 0.9469`, `V̇₂ = 3,511.2 m³/s` | `0.0000%` |
| **`MOD-01` LP Turbine (Hot Day)** | `38.0 bar / 535.0 °C → 0.415 bar`, `η_dry = 0.90`, `ṁ = 407.0 kg/s` | `376.205 MW`, `x₂ = 0.9792`, `V̇₂ = 1,537.5 m³/s` | `376.205 MW`, `x₂ = 0.9792`, `V̇₂ = 1,537.5 m³/s` | `0.0000%` |
| **`MOD-01` Condenser (`HEI 2629`)** | `0.060 bar`, `x = 0.917`, `CW 21.7 → 33.4 °C`, `407.0 kg/s`, `ΔT_sub = 0` | `901.389 MW`, `TTD = 2.760 K`, `LMTD = 7.065 K`, `ṁ_cw = 18,426.5 kg/s` | `901.389 MW`, `TTD = 2.760 K`, `LMTD = 7.065 K`, `ṁ_cw = 18,428.6 kg/s` | `0.011%` |
| **`MOD-02` CTI Tower (`B5`)** | `z = 1,650 m` (`83.01 kPa`), `20 °C / 50% RH`, `L/G = 1.20`, `CoC = 5.0` | `KaV/L = 1.582`, `Evap = 307.2 kg/s` (`1,106 t/h`), `MU = 384.1 kg/s` (`1,383 t/h`) | `KaV/L = 1.580`, `Evap = 307.1 kg/s`, `T_wb = 13.30 °C` | `0.129%` |

- Reheat-pressure invariance sweep (`p_rh = 30–45 bar` at `161 / 535 / 535`): `Δw_net` holds between `−7.72%` and `−7.71%` (`Δη_id = −2.55` to `−2.52 %-pts`).
- Actual LP exhaust specific volume drops `−60.4%` (`21.77 → 8.63 m³/kg`), explaining why Units 4–6 require 5 LP stages per flow versus 4 LP stages per flow on Units 1–3 (`Henderson, p. 116`).
- On a `34 °C / 30% RH` Highveld afternoon (`T_wb = 20.02 °C`), `+14 K` warmer air directly lifts condensing temperature whilst `−4.8%` air density (`0.982 → 0.935 kg/m³`) and `+37 MW` extra rejected heat widen ITD from `36.1 K` to `42.7 K` (`41.5 kPa`, `76.7 °C`, `−37 MW` gross output).

![T–Q condensation pinch profile beside live MOD-01 Surface Condenser capture](./img/fig02-live-condenser-hei2629.png)

![Highveld psychrometric comparison, ASME PTC 23 cooling-tower closure, and seasonal backpressure envelope](./img/fig03-highveld-tower-seasonal.png)

---

## 4. Scope Boundaries

1. Ideal `MOD-03` thermal efficiency (`45.1%`) is strictly separated from real plant sent-out LHV efficiency (`~37%`); only the relative cold-sink delta is compared across matched boilers.
2. Condenser steam mass flow (`407.0 kg/s`, implied boiler efficiency `η_B ≈ 89.9% LHV`), Highveld elevation (`1,650 m`), RH (`30–50%`), `L/G` (`1.20`), and `CoC` (`5.0`) are inferred or parametric inputs.
3. Air-cooled condenser fin-tube fouling, wind recirculation, and two-shifting start-up losses are outside the steady-state model boundary.

---

## 5. Primary References

1. Henderson, C. (2007). *Fossil Fuel-Fired Power Generation: Case Studies of Recently Constructed Coal- and Gas-Fired Power Plants*. OECD/IEA, pp. 110–120.
2. IAPWS R7-97 (2012). *Industrial Formulation 1997 for Water and Steam*.
3. HEI 2629 (2012). *Standards for Steam Surface Condensers*, 11th Ed., §4.1.2 (5 °F / 2.78 K practical minimum TTD).
4. HEI 3087 (2011) & ASME PTC 30.1-2007. *Air-Cooled Steam Condensers*.
5. ASME PTC 23-2003. *Atmospheric Water Cooling Equipment*.
6. ASHRAE RP-1485 (2009). *Thermodynamic Properties of Real Moist Air, Dry Air, Steam, Water, and Ice*.

---

**Non-Affiliation & Analytical Support Notice:** Flinke Labs Technologies has no affiliation with or endorsement by OECD/IEA, Eskom, ASME, IAPWS, HEI, or ASHRAE. Flinke Thermofluid Studio is provided “AS IS” for analytical support and academic instruction only. Independent verification by a qualified professional engineer is mandatory prior to detailed design or safety-critical use. See [../../NOTICE.md](../../NOTICE.md).

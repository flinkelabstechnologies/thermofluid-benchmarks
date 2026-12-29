# Technical Brief 01 — Why Constant Dry-Steam Efficiency Overestimates Wet-Stage Steam Turbine Output

> **Canonical Web Version (MathML + Interactive Responsive Tables):** [https://flinkelabstechnologies.github.io/articles/wet-steam-turbine-baumann-benchmark/](https://flinkelabstechnologies.github.io/articles/wet-steam-turbine-baumann-benchmark/)  
> **Run Offline on Android:** [Flinke Thermofluid Studio v1.0.0 on Google Play](https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid)

![Live Mollier h–s diagram from Flinke Thermofluid Studio v1.0.0](./img/fig01-mollier-overview.png)

## 1. Benchmark Definition

- **Inlet steam:** $p_1 = 100.0\text{ bar}$, $T_1 = 500.0\text{ °C}$ ($h_1 = 3{,}375.06\text{ kJ/kg}$, $s_1 = 6.5993\text{ kJ/(kg·K)}$)
- **Exhaust pressure:** $p_2 = 0.050\text{ bar}$ ($h_{2s} = 2{,}011.58\text{ kJ/kg}$, $\Delta h_{\text{is}} = 1{,}363.48\text{ kJ/kg}$)
- **Mass flow & efficiencies:** $\dot{m} = 10.0\text{ kg/s}$, $\eta_{\text{dry}} = 0.850$, $\eta_{\text{mg}} = 0.985$, $\alpha = 1.0$

All **Model C** results were executed and captured inside **Flinke Thermofluid Studio v1.0.0** (compiled offline `IAPWS-IF97` engine) and cross-checked independently against `CoolProp` (MIT):

- $|\Delta h_1| = 0.0690\text{ kJ/kg}$, $|\Delta h_{2s}| = 0.0428\text{ kJ/kg}$ (**$< 0.002\%$ relative error**).

Models A and B are external theoretical comparison baselines.

## 2. Physical Loss Mechanisms Below $x = 1.0$

1. **Wilson Line & Non-Equilibrium Condensation:** Transit times through LP nozzles ($\sim 10^{-4}\text{ s}$) outpace equilibrium nucleation, keeping vapour supersaturated (subcooled $\approx 30\text{–}40\text{ K}$) until the Wilson zone ($x \approx 0.96\text{–}0.97$).
2. **Droplet Slip & Aerodynamic Drag:** Liquid water is **400× to 28,000×** denser than LP vapour across `4.4–0.05 bar`. Whilst sub-micron fog tracks vapour closely, coarse droplets shed from stator trailing edges lag behind, converting recoverable kinetic energy into internal friction loss.
3. **Rotor Braking & Leading-Edge Erosion:** Slow coarse droplets strike moving LP blades at negative incidence angles, creating braking torque and leading-edge erosion — motivating the screening guideline $x_2 \ge 0.880$ ($y_2 \le 12\%$).

## 3. Governing Formulation (Partitioned Wet-Only Baumann Rule)

**Step 1 — Saturation crossing ($x = 1.0$):**

$$h_1 - \eta_{\text{dry}} \left[ h_1 - h_{\text{is}}(p_{\text{cross}}, s_1) \right] = h_{\text{g}}(p_{\text{cross}})$$

Yields $p_{\text{cross}} = 4.377\text{ bar}$, $T_{\text{sat}} = 146.89\text{ °C}$, $h_{\text{g}} = 2{,}742.14\text{ kJ/kg}$, and $\Delta h_{\text{is,wet}} = 618.87\text{ kJ/kg}$ (**45.4%** of total $\Delta h_{\text{is}}$).

**Step 2 — Iterative wet-stage efficiency & overall turbine efficiency:**

$$\eta_{\text{wet}} = \eta_{\text{dry}} \left[ 1 - \alpha \left( 1 - \bar{x} \right) \right], \qquad \bar{x} = \frac{1 + x_2}{2}$$

$$h_2 = h_{\text{g}}(p_{\text{cross}}) - \eta_{\text{wet}} \, \Delta h_{\text{is,wet}}, \qquad \eta_{\text{ov}} = \frac{h_1 - h_2}{\Delta h_{\text{is}}}$$

## 4. Three-Model Benchmark ($p_2 = 0.050\text{ bar}$, $\alpha = 1.0$)

| Model | $\eta_{\text{ov}}$ [%] | $h_2$ [kJ/kg] | $x_2$ [−] | $y_2$ [%] | $P_{\text{e}}$ [MWₑ] | $\Delta P_{\text{e}}$ vs C | Erosion Flag ($x_2 < 0.880$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **A · Constant Dry\*** | 85.00% | 2,216.10 | 0.8578 | 14.22% | 11.416 | +332.4 kWₑ (+3.00%) | Flagged (high moisture) |
| **B · Naive Global Baumann\*** | 80.12% | 2,282.62 | 0.8852 | 11.48% | 10.761 | −322.8 kWₑ (−2.91%) | False "Safe" |
| **C · Flinke App (PTC 6A)** | **82.525%** | **2,249.85** | **0.8717** | **12.83%** | **11.083** | **Live App Reference** | **Flagged (Risk)** |

*\*Models A and B are external theoretical comparison baselines; Flinke Thermofluid Studio executes Model C exclusively.*

- **Model A** overestimates **generator output** by **+332.4 kWₑ (+3.00%)** and underpredicts condenser heat duty by **337.5 kWₜₕ** (internal shaft-power difference before $\eta_{\text{mg}} = 0.985$).
- **Model B** underestimates output by **−322.8 kWₑ (−2.91%)** **and** artificially pushes $x_2$ to **0.8852** (false "safe" erosion reading).
- **Second-Law check (Model C, internal basis, $T_0 = 298.15\text{ K}$):** $\Delta s_{\text{gen}} = +0.7786\text{ kJ/(kg·K)}$, $\dot{E}_{\text{dest}} = 2.321\text{ MW}$, $\eta_{II} = 82.90\%$.

![Live MOD-01 Turbine Panel Capture](./img/fig02-live-app-turbine-output.png)

## 5. Condenser Backpressure Sweep (0.040–0.500 bar)

| $p_2$ [bar] | $T_{\text{sat}}$ [°C] | $x_2$ (App) | $\eta_{\text{ov}}$ [%] | $P_{\text{e}}$ [MWₑ] | Dry Bias\* [kWₑ] | Bias [%] |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0.040 | 28.96 | 0.8677 | 82.39% | 11.261 | +356.2 | +3.16% |
| **0.050** | **32.88** | **0.8717** | **82.525%** | **11.083** | **+332.4** | **+3.00%** |
| 0.080 | 41.51 | 0.8806 | 82.81% | 10.694 | +283.2 | +2.65% |
| 0.150 | 53.97 | 0.8935 | 83.20% | 10.139 | +219.6 | +2.17% |
| 0.500 | 81.32 | 0.9224 | 83.97% | 8.950 | +109.6 | +1.22% |

## 6. Empirical Factor $\alpha \in [0.8, 1.2]$ Uncertainty Band ($p_2 = 0.050\text{ bar}$)

| $\alpha$ | $\eta_{\text{wet}}$ [%] | $\eta_{\text{ov}}$ [%] | $x_2$ [−] | $P_{\text{e}}$ [MWₑ] | Dry Bias vs Model A |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0.8\* | 80.55% | 82.98% | 0.8691 | 11.144 | +271.3 kWₑ (+2.43%) |
| **1.0 (Live App)** | **79.546%** | **82.525%** | **0.8717** | **11.083** | **+332.4 kWₑ (+3.00%)** |
| 1.2\* | 78.58% | 82.09% | 0.8741 | 11.024 | +391.3 kWₑ (+3.55%) |

## 7. LP Reheat Proof (20.0 bar, 500.0 °C → 0.050 bar)

- Saturation crossing drops from **4.377 bar** to **0.2131 bar**.
- Exhaust quality rises from **0.8717** (12.83% moisture) to **0.9546** (4.54% moisture, **Low / Safe**).
- Wetness penalty shrinks from **−2.475 %-pts** to **−0.3105 %-pts** ($\eta_{\text{ov}} = 84.69\%$).
- Dry-model overestimation drops from **+3.00%** to **+0.37%**.
- Internal exergy destruction drops from **2.321 MW** to **1.792 MW** ($\eta_{II} = 85.03\%$ internal basis).

![Live LP Reheat Capture and Field Checklist](./img/fig03-reheat-proof-checklist.png)

## 8. Primary Bibliography

1. **IAPWS R7-97(2012)** — *Revised Release on the IAPWS Industrial Formulation 1997 for the Thermodynamic Properties of Water and Steam*.
2. **Baumann, K. (1921)** — *Some Recent Developments in Large Steam Turbine Practice*, *Journal of the Institution of Electrical Engineers*, Vol. 59, No. 302, pp. 565–623.
3. **ASME PTC 6 & PTC 6A** — *Steam Turbines Performance Test Codes & Appendix A*.
4. **Cotton, K. C. (1998)** — *Evaluating and Improving Steam Turbine Performance*, Cotton Fact Inc.
5. **Gyarmathy, G. (1962)** — *Foundations of a Theory of the Wet-Steam Turbine* (*Grundlagen einer Theorie der Nassdampfturbine*), ETH Zurich Bulletin No. 6 (USAF trans. FTD-TT-63-785).
6. **Wilson, C. T. R. (1897)** — *Condensation of Water Vapour in the Presence of Dust-Free Air and Other Gases*, *Phil. Trans. R. Soc. Lond. A*, Vol. 189, pp. 265–307.
7. **Bell, I. H., Wronski, J., Quoilin, S., & Lemort, V. (2014)** — *Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source Thermophysical Property Library CoolProp*, *Ind. Eng. Chem. Res.*, Vol. 53, No. 6, pp. 2498–2508.

---

*Analytical Support Notice: Flinke Thermofluid Studio is provided "AS IS" for analytical support and academic instruction only. No affiliation with or endorsement by ASME, IAPWS, ISO, or ASHRAE. Independent verification by a qualified professional engineer is mandatory prior to detailed design or safety-critical use.*

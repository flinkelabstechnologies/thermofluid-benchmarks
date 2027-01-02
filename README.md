# Flinke Thermofluid Studio — Verification Benchmarks & Technical Briefs

[![Official Portal](https://img.shields.io/badge/Portal-flinkelabstechnologies.github.io-0f4c81)](https://flinkelabstechnologies.github.io/)
[![Technical Briefs](https://img.shields.io/badge/Briefs-Open_Access-0f6e56)](https://flinkelabstechnologies.github.io/articles/)
[![Google Play](https://img.shields.io/badge/Android-Google_Play-141414)](https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid)

Reproducible engineering verification benchmarks, mathematical derivations, and live oracle cross-checks published by **Flinke Labs Technologies** for **[Flinke Thermofluid Studio v1.0.0](https://flinkelabstechnologies.github.io/)**.

> **Proprietary Software Notice:** This repository contains **documentation, verification tables, and benchmark figures only (0% application source code)**. Flinke Thermofluid Studio itself is proprietary commercial software governed by [EULA v1.1](https://flinkelabstechnologies.github.io/eula.html).

---

## Published Technical Briefs

| Brief | Topic | Governing Formulations | Live App Verification | Links |
| :---: | :--- | :--- | :--- | :--- |
| **03** | **Why a 200 m Cooling Tower Beat Ultra-Supercritical Steam: Niederaussem BoA** | `IAPWS-IF97`, `ISO 10628-2`, `HEI 2629`, `ASME PTC 23`, `ASHRAE RP-1485` | `Mode F` `47.46%–52.07%` (`0.0000%` closure), `ΣUA −14.3%`, `67` checks, max `Δ = 0.1035%` | [GitHub Brief](./briefs/03-niederaussem-boa-cold-end/) · [Web Article](https://flinkelabstechnologies.github.io/articles/niederaussem-boa-cold-end-vs-usc/) |
| **02** | **Same Boiler, 56 MW Missing: Dry vs. Wet Cooling at Majuba Power Station** | `IAPWS-IF97`, `HEI 2629`, `ASME PTC 23`, `ASHRAE RP-1485` | `465.667 / 421.536 MW` LP turbine, `TTD = 2.760 K`, `1,106 t/h` evap, max `Δ = 0.129%` | [GitHub Brief](./briefs/02-majuba-dry-vs-wet-cooling/) · [Web Article](https://flinkelabstechnologies.github.io/articles/majuba-dry-vs-wet-cooling-benchmark/) |
| **01** | **Why Constant Dry-Steam Efficiency Overestimates Wet-Stage Steam Turbine Output** | `IAPWS-IF97`, `ASME PTC 6A`, Baumann (1921) | `11.083 MWₑ`, `η_ov = 82.525%`, `x₂ = 0.8717`, `Δ < 0.002%` | [GitHub Brief](./briefs/01-wet-steam-turbine-baumann/) · [Web Article](https://flinkelabstechnologies.github.io/articles/wet-steam-turbine-baumann-benchmark/) |

---

## Core Governing Formulations Preview

**Brief 03 — Equivalent Carnot Ratio & LP Exhaust Leaving Loss (`MOD-03 Mode F` / `MOD-01`):**

$$\eta_{\text{Carnot}} = 1 - \frac{T_c}{\bar{T}_{\text{in}}}, \qquad \Delta h_{\text{leave}} = \frac{c_{\text{ax}}^2}{2} = \frac{1}{2}\left(\frac{\dot{m}\, v_2}{A_{\text{ann}}}\right)^2$$

**Brief 02 — ASME PTC 23 Cooling-Tower Merkel Number (4-Point Chebyshev):**

$$\frac{KaV}{L} = \frac{\Delta h_w}{4} \sum_{\xi \in \{0.1, 0.4, 0.6, 0.9\}} \frac{1}{h_{\text{sat}}(T_{w,\xi}) - h_{a,\xi}}$$

**Brief 01 — ASME PTC 6A Wet-Region-Only Baumann Rule ($x \le 1.0$):**

$$\eta_{\text{wet}} = \eta_{\text{dry}} \left[ 1 - \alpha \left( 1 - \bar{x} \right) \right], \qquad \bar{x} = \frac{1 + x_2}{2}$$

---

## Quick Links

- **Official Portal:** https://flinkelabstechnologies.github.io/
- **Technical Briefs Hub:** https://flinkelabstechnologies.github.io/articles/
- **Google Play Store (Android, 100% offline):** https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid
- **LinkedIn Company Page:** https://www.linkedin.com/company/flinkelabs
- **Privacy Policy:** https://flinkelabstechnologies.github.io/privacy-policy.html
- **EULA (v1.1):** https://flinkelabstechnologies.github.io/eula.html
- **Errata & Support:** [contact.flinkelabs@gmail.com](mailto:contact.flinkelabs@gmail.com)

---

© 2027 Flinke Labs Technologies. Analytical support only — see [NOTICE.md](./NOTICE.md).

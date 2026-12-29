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
| **01** | **Why Constant Dry-Steam Efficiency Overestimates Wet-Stage Steam Turbine Output** | `IAPWS-IF97`, `ASME PTC 6A`, Baumann (1921) | `11.083 MWₑ`, `η_ov = 82.525%`, `x₂ = 0.8717`, CoolProp `Δ < 0.002%` | [GitHub Brief](./briefs/01-wet-steam-turbine-baumann/) · [Web Article](https://flinkelabstechnologies.github.io/articles/wet-steam-turbine-baumann-benchmark/) |

---

## Core Governing Formulation Preview (Brief 01)

Consistent with `ASME PTC 6A`, the empirical Baumann wetness penalty is applied strictly to the wet enthalpy drop below the saturated vapour locus ($x = 1.0$):

$$\eta_{\text{wet}} = \eta_{\text{dry}} \left[ 1 - \alpha \left( 1 - \bar{x} \right) \right], \qquad \bar{x} = \frac{1 + x_2}{2}$$

$$h_2 = h_{\text{g}}(p_{\text{cross}}) - \eta_{\text{wet}} \, \Delta h_{\text{is,wet}}, \qquad \eta_{\text{ov}} = \frac{h_1 - h_2}{\Delta h_{\text{is}}}$$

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

© 2026 Flinke Labs Technologies. Analytical support only — see [NOTICE.md](./NOTICE.md).

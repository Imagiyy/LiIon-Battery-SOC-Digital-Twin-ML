# Technical Details & Formulations — Battery SOC Digital Twin

Deep architectural, mathematical, and dashboard documentation companion to the [main README](../README.md).

---

## 1. Physical Problem & Virtual Hardware Chain

Traditional Coulomb Counting integrates current over time:

$$\text{SOC}(t) = \text{SOC}(0) - \frac{1}{C_{\text{nominal}}} \int_0^t i(\tau) \, d\tau$$

Because real sensors introduce DC offset bias (`+30 mA`), initial state uncertainty `SOC(0)`, and `IR` voltage drops under active load, open-loop integration accumulates unbounded error over multi-hour cycles.

The virtual hardware pipeline models:
- **Resistor Voltage Divider:** `0.5` step-down ratio matching the `0 – 3.3 V` ESP32 ADC range.
- **ESP32 12-bit SAR ADC:** `0 – 4095` codes (`V_ref = 3.3 V`) plus `5 mV` RMS Gaussian thermal noise.
- **Current Shunt Sensor:** Injected `+30 mA` DC bias offset.
- **TP4056 Linear Charger Controller:** State machine managing `CHARGING`, `DISCHARGING`, and `CHARGED_STANDBY` CV termination (`CHRG` / `STDBY` telemetry).

---

## 2. State of Health (SOH) Dual Aging Fusion

### Capacity Fade (`SOH_C`)
$$SOH_C = \frac{C_{\text{actual}}}{C_{\text{nominal}}} \times 100\% \quad (C_{\text{nominal}} = 2.65\text{ Ah})$$
- Models capacity fade via square-root Fickian diffusion throughput ($\Delta C = \alpha_{\text{fade}} \cdot \sqrt{Ah_{\text{throughput}}}$) validated across 30 NASA discharge cycles (`2.65 Ah -> 2.29 Ah`).

### Resistance Fade (`SOH_R`)
$$SOH_R = \max\left(0, \min\left(100, \frac{R_{\text{eol}} - R_0}{R_{\text{eol}} - R_{\text{fresh}}} \times 100\%\right)\right)$$
- Fresh baseline $R_{\text{fresh}} = 55\text{ m}\Omega$, end-of-life $R_{\text{eol}} = 110\text{ m}\Omega$, recursive smoothing $R_{0,k} = (1 - \gamma)R_{0,k-1} + \gamma(|\Delta V|/|\Delta I|)$ on load steps $|\Delta I| \ge 150\text{ mA}$ ($\gamma = 0.015$).

### Combined Score & Health Tiers
$$SOH = 0.60 \cdot SOH_C + 0.40 \cdot SOH_R$$
- `EXCELLENT` ($\ge 92\%$) · `GOOD` ($85–92\%$) · `MODERATE AGING` ($80–85\%$) · `END OF LIFE` ($< 80\%$), with RUL cycle projection to 80% EOL.

---

## 3. Nonlinear Kalman Filters (EKF & SPKF)

Benchmarked on a **1-RC Thevenin Equivalent Circuit Model (ECM)** ($x = [\text{SOC}, V_p]^T$, $\tau = R_1 C_1 = 60\text{ s}$):
- $V_{\text{terminal}} = V_{\text{OCV}}(\text{SOC}) - V_p - I \cdot R_0$
- 6th-order polynomial fit: $V_{\text{OCV}}(s) = -38.15 s^6 + 132.89 s^5 - 181.70 s^4 + 123.61 s^3 - 43.20 s^2 + 7.72 s + 3.00$.
- **EKF:** Computes analytical Jacobian $H_k = [dV_{\text{OCV}}/d\text{SOC}, -1]$ at each step.
- **SPKF / UKF:** Propagates $2L+1 = 5$ deterministic sigma points ($\alpha=1.0, \beta=2.0, \kappa=1.0$) around steep voltage knees without Jacobian linearization.

---

## 4. Embedded Firmware Micro-Benchmark (`MLP 3-16-1`)

| Metric | Measured Value | Implementation Note |
| :--- | :---: | :--- |
| Architecture | `3 -> 16 -> 1` | Inputs `[V, I, V_smooth]`, `tanh` hidden layer |
| Trainable Parameters | **81** | $W_1$ (48) + $b_1$ (16) + $W_2$ (16) + $b_2$ (1) |
| FP32 Flash / RAM | **348 bytes** | Weights (`324 B`) + scaler constants (`24 B`) |
| Multiply-Accumulates | **64 MACs** | $3 \times 16 + 16 \times 1$ per inference |
| Host Scalar Latency | **6.03 µs** | Single-core Xtensa-portable C |
| INT8 Impact | **0.15 % pts** | Negligible accuracy delta under 8-bit quantization |
| C vs Python Parity | **0.000027 %** | Matches Python to $2.7 \times 10^{-5}$ |

---

## 5. Web Dashboard (6 Tabs) & Cross-Platform UI

1. **Live Twin:** SVG SOC gauge, SOH/RUL monitoring card, live hardware signal chain, Wi-Fi JSON inspector, speed multipliers (`1x–100x`), live noise/offset sliders, multi-curve plots, and CSV export.
2. **Evaluation:** Algorithm recommendation banner, multi-algorithm scorecard, 30-cycle SOH degradation table, held-out metrics across `0.5 A – 3.0 A`.
3. **Model Explorer:** Interactive `3-16-1` network visualization, 348 B memory footprint breakdown, and width/depth Pareto ablations.
4. **Data Explorer:** Visualizer across 60 NASA cycling files, 5.0 s resampling histogram, and 4-wire Kelvin contact spread (`Vbat1–Vbat4`).
5. **Custom Import & Predict:** Drag-and-drop CSV/Excel inference, interactive plotting, `.xlsx` export, and live twin replay.
6. **About:** Academic deliverables, author roster, and governing equations.

UI relies on `scrollbar-gutter: stable`, horizontal `.table-container` scroll wrappers, and `min-width: 0` grid rules for consistent ClearType/Chromium rendering on Windows, macOS, and Linux.

---

## 6. Known Limitations

- **Cycle vs Cell Generalisation:** Held-out cycles come from the same physical NASA cells under different C-rates (`0.5 A – 3.0 A`) rather than unseen cell chemistries or manufacturers.
- **Label Derivation:** Reference SOC ground truth derives from normalized Coulomb Counting capacity per cycle.
- **Short vs Multi-Hour Drift:** Over short high-rate cycles with known initial SOC, Coulomb Counting remains accurate; over multi-hour cycles or offset initialization, ML estimates stay bounded while open-loop integration drifts.

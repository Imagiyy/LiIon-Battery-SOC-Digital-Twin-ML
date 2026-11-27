# 🔋 Machine-Learning SOC Estimation Digital Twin
### Virtual ESP32 + TP4056 + 18650 Li-ion Cell (Driven by NASA Cycling Data)

Hardware-in-the-loop digital twin for real-time Lithium-ion State of Charge (SOC) and State of Health (SOH) estimation, benchmarking a **348-byte `MLP 3-16-1` (`6.03 µs`)** C99 model against EKF, SPKF, Random Forest, and Coulomb Counting across NASA cycling data.

[![Live Demo](https://img.shields.io/badge/Demo-Vercel%20Live-15803d?style=for-the-badge&logo=vercel)](https://digital-twin-ml-based-battery-soc-e.vercel.app)
[![Python](https://img.shields.io/badge/Python-3.10%2B-2563eb?style=for-the-badge&logo=python&logoColor=white)](requirements.txt)
[![Footprint](https://img.shields.io/badge/Firmware-348%20B%20%7C%206.03%20%C2%B5s-0f766e?style=for-the-badge)](#multi-algorithm-scorecard)
[![Hardware](https://img.shields.io/badge/Target-ESP32%20%2B%20TP4056-475569?style=for-the-badge)](#architecture--virtual-signal-chain)

![Held-out test cycle SOC tracking comparison](report/figures/held_out_tracking.png)

---

## ⚡ Quickstart

### Linux / macOS (`Makefile`)

```bash
git clone https://github.com/Imagiyy/Digital-Twin--ML-Based-Battery-SOC-Estimation.git
cd Digital-Twin--ML-Based-Battery-SOC-Estimation
pip install -r requirements.txt

make setup       # Verify Python dependencies
make prep        # Resample 60 NASA files to 5s grid & compute causal features
make train       # Train MLP 3-16-1 with noise augmentation & export C header
make serve       # Launch live dashboard at http://localhost:8000
```

### Windows (1-Click Launcher) & Excel Inference

```cmd
:: Automated Windows setup, training, tests, and browser launch
run_windows.bat

:: Or run inference directly on the bundled sample Excel cycle
python src/predict_excel.py sample_battery_data.xlsx --export predictions.xlsx
```

Run verification tests (`pytest` + host C golden-vector parity):

```bash
make test        # Run Python unit & integration suite in tests/
make test-c      # Compile & verify C99 firmware parity against golden vectors
```

---

## 📊 Multi-Algorithm Scorecard

Evaluated on 7 held-out NASA 18650 cycles (`Discharge 02`, `Pair 10`, `Pair 20`, `Pair 30`) with injected `$5\text{ mV}$` ADC RMS noise and `$+30\text{ mA}$` shunt DC bias:

| Rank | Algorithm | Avg MAE (%) | MCU Latency | Flash / RAM | Bias Resilience |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **MLP 3-16-1 (Proposed)** | **1.25 %** | **6.03 µs** | **348 B** | **Bounded (< 1.5% across runs)** |
| 2 | Random Forest (30 trees) | 2.04 % | 24.8 µs | > 120 KB | High |
| 3 | Linear Regression | 3.02 % | 2.40 µs | 32 B | Underfits non-linear knees |
| 4 | SPKF (Unscented Kalman) | 6.02 % | 118.5 µs | 3.4 KB | Drifts under shunt DC bias |
| 5 | EKF (Extended Kalman) | 6.02 % | 42.1 µs | 1.85 KB | Drifts under shunt DC bias |
| 6 | Coulomb Counting | 2.24 %* | 1.10 µs | 16 B | Drifts > 13% on multi-hour runs |
| 7 | OCV Lookup Table | 9.75 % | 4.50 µs | 120 B | Rest only (fails under load) |

*\*Coulomb Counting MAE assumes zero initial SOC error; `-10%` initial error degrades average MAE to `11.23%`.*

---

## 🧠 Architecture & Virtual Signal Chain

```mermaid
flowchart LR
    A["NASA 18650<br/>Cycling Data"] --> B["Divider (÷2)<br/>& 12-bit SAR ADC<br/>(+5mV Noise)"]
    B --> C["Current Shunt<br/>(+30mA DC Bias)"]
    C --> D["TP4056 Charger<br/>FSM & Firmware"]
    D --> E["MLP 3-16-1 (C99)<br/>+ Dual SOH + EKF/SPKF"]
    E --> F["FastAPI Twin<br/>Dashboard (:8000)"]
```

- **Causal Embedded Features:** Estimates SOC directly from `[V, I, V_smooth]` (`60 s` causal window) — eliminating current-bias drift and OCV rest requirements.
- **Dual SOH Aging Fusion:** Combines capacity fade (`SOH_C`) and dynamic load-step resistance growth (`SOH_R`) into combined `SOH` and RUL estimates.
- **Custom Excel Replay:** Upload `.xlsx` files via CLI (`src/predict_excel.py`) or the Web UI **Custom Data Import** tab to evaluate and replay cycles live.

<details>
<summary>📈 Additional held-out metrics, plots, Excel schema &amp; manual Windows setup</summary>

### Held-Out Cycle Breakdown (`5 mV` Noise + `30 mA` Offset)

| Held-Out Test Cycle | Rate | Duration | ML MAE | ML RMSE | Coulomb Counting MAE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Discharge 02` | 0.5 A | 5.87 h | **1.28 %** | 1.69 % | 3.32 % |
| `Pair 10 (Dis + Chg)` | 1.0 A | 6.06 h | **1.16 %** | 1.57 % | 2.37 % |
| `Pair 20 (Dis + Chg)` | 2.0 A | 3.08 h | **1.07 %** | 1.49 % | 0.95 % |
| `Pair 30 (Dis + Chg)` | 3.0 A | 2.18 h | **1.49 %** | 2.12 % | 2.33 % |

![Baselines comparison plot](report/figures/baselines_comparison.png)

### Excel Import Column Schema
- `Time` (seconds), `Voltage` (V), `Current` (A, positive discharge), `Temperature` (°C, optional), `SOC_True` (%, optional).

### Manual Windows Command Prompt Setup
```cmd
python -m venv .venv && call .venv\Scripts\activate.bat
pip install -r requirements.txt
python -m src.data_prep && python -m src.train && python -m src.mlp_infer
python -m pytest tests/ -v
python -m src.server
```

For C parity verification on Windows: `gcc -O3 -I firmware\include firmware\test\test_c_parity.c -o firmware\test\test_c_parity.exe`

</details>

> 📖 **Deep Technical Reference:** Mathematical derivations for **Dual-Metric SOH**, **1-RC Thevenin ECM / EKF / SPKF**, full **Firmware Micro-Benchmarks**, **6-Tab Web Dashboard Specs**, and **Known Limitations** are documented in [`docs/TECHNICAL_DETAILS.md`](docs/TECHNICAL_DETAILS.md).

---

## 👥 Project Team & Contact

Developed by **Maanas S**, **Abrar M**, **Abhinav Pradeep**, and **Varun Ladda** (*Department of Electrical & Electronics Engineering, Amrita School of Engineering*).

- **Live Demo:** [digital-twin-ml-based-battery-soc-e.vercel.app](https://digital-twin-ml-based-battery-soc-e.vercel.app)
- **Issues & Feedback:** [GitHub Issues](https://github.com/Imagiyy/Digital-Twin--ML-Based-Battery-SOC-Estimation/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)

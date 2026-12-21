# Cyber-Secure Predictive Maintenance for Oil & Gas Wells

A dual-layer OT/SCADA decision-support system for Electric Submersible Pump (ESP) operations. Predictive maintenance models normally trust sensor telemetry by default: if a pressure gauge freezes or gets spoofed, the model can hide an impending mechanical failure or trigger a false shutdown.

This project pairs **equipment failure prediction** with **cyber and sensor-integrity detection**, wrapped in a 4-tab web dashboard with a wellhead digital twin, an interactive attack/fault simulator, and a physics-based incident replay lab.

## System Architecture

![System Architecture Flow](report_figures/fig_3_1_system_architecture_flow.png)

1. **Layer 1 — Predictive Maintenance (`HistGradientBoostingClassifier`, `Random Forest`):** Estimates ESP degradation and downtime risk from multivariate wellhead and downhole telemetry (pressures, flow rates, water cut, motor current, RPM, temperature, and 15-minute rolling statistics).
2. **Layer 2 — Cyber and Sensor Integrity (Physics-Informed `Isolation Forest`):** Flags five SCADA anomaly classes separately from mechanical wear: *Sensor Spike*, *Slow Drift*, *Sensor Freezing*, *False-Data Injection*, and *Physical Flow Inconsistency*.

## Model Results (Chronological Split)

Dataset: `wellhead_scada_2month_telemetry.csv` — **86,400 minute-level rows** (`60,479` train / `25,921` test split at `2026-08-11 23:59:00`, `0` missing values). Source metrics live in [`model_evaluation_summary.json`](model_evaluation_summary.json).

![Confusion Matrix and Cyber Recall](report_figures/fig_6_2_confusion_and_cyber_recall.png)

### Layer 1: Predictive Maintenance Benchmark

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 99.55% | 98.91% | 95.48% | 0.9717 | 0.9953 |
| Decision Tree | 99.66% | 99.12% | 96.71% | 0.9790 | 0.9834 |
| Random Forest | 99.74% | **100.00%** | 96.81% | 0.9838 | **0.9986** |
| HistGradientBoosting (XGBoost-style) | **99.78%** | 99.66% | **97.67%** | **0.9865** | 0.9973 |

### Layer 2: Cyber and Sensor Anomaly Detection

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC | False Positives |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Isolation Forest (Physics-Informed)** | **99.73%** | **100.00%** | 94.65% | **0.9725** | 0.9926 | **0** |
| One-Class SVM (Baseline) | 92.06% | 38.46% | 99.38% | 0.5546 | 0.9955 | 2,051 |

### Recall by SCADA Anomaly Type (Physics-Informed Isolation Forest)

| Anomaly Type | Test Minutes | Detection Rate | Mean Score |
| :--- | :---: | :---: | :---: |
| Sensor Spike | 150 | 100.0% | 92.0 |
| False-Data Injection | 210 | 100.0% | 94.0 |
| Physical Inconsistency | 420 | 100.0% | 94.0 |
| Sensor Freezing | 210 | 93.81% | 84.5 |
| Slow Sensor Drift | 300 | 81.33% | 69.7 |

## Interactive 4-Tab Web Dashboard

Launched via `python server.py` at `http://localhost:8505`:

1. **Live Well Monitor:** Animated 6-zone Well Digital Twin (`Well W-001`), Dual-AI verdict cards, and a 24-hour interactive trend player with color-coded risk zones.
2. **Interactive Simulator:** Adjust pressures, RPM, motor current, and flow rates or inject cyber/sensor attacks, click affected well components to inspect the failure, and apply one-click repairs.
3. **Incident Replay Lab (Case Studies):** Minute-by-minute replays comparing *As Happened* vs. *With Fixes*:
   - **OISD Onshore Workover Rig Gas Blowout (India, Feb 2026):** Fluid swap, wireline perforation, gas influx, trip-tank isolation, and BOP shear-ram vs. blind-ram outcome (`BLOWOUT -> CONTROLLED / SAFE`).
   - **Equinor Deepsea Bollsta Well-Control Incident (Norway, Sep 2025):** Faulty logging calibration, frozen delta-P gauge, outer barrier failure, and gas release at casing cut (`RELEASE -> SAFE`).
   - **Oil India Tank Farm Indirect Bath Heater Fire (Assam, Nov 2026):** Hypothetical training reconstruction of one plausible pathway (passing isolation valve, residual vapour, hot work; `FIRE -> SAFE`).
4. **ML Model Results:** Interactive view of chronological benchmark metrics and feature importances.

![Incident Replay Comparison](report_figures/fig_7_1_case_studies_replay_comparison.png)

> **Data disclaimer:** Numerical time-series in the Incident Replay Lab (depths, pressures, flow rates, LEL, timing) are illustrative engineering reconstructions for decision-support demonstration, not raw incident telemetry. For the Oil India case, the official inquiry into the ignition source was ongoing in the supplied press release.

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch the Interactive Dashboard

```bash
python server.py
```

Open `http://localhost:8505` in your browser.

### 3. (Optional) Regenerate Data, Retrain Models, and Run Checks

Pre-trained models (`trained_models_bundle.pkl`), evaluation outputs (`model_evaluation_summary.json`), and case-study CSVs (`case_studies/`) are already included. To rebuild or test them:

```bash
python generate_scada_dataset.py
python ml_pipeline.py
python generate_case_study_datasets.py
python test_case_sims.py
```

### 4. Cloud Deployment (Render)

`render.yaml` is included for free-tier Render deployment (`python server.py`, binding `0.0.0.0:$PORT` with `/health` probe). Connect the repository in **Render -> New -> Blueprint** (or create a Web Service with start command `python server.py` and health check path `/health`).

## Repository Contents

- `server.py`, `dashboard.html`, `app.py` — Custom web dashboard and backend API
- `ml_pipeline.py`, `trained_models_bundle.pkl`, `model_evaluation_summary.json` — Training and chronological evaluation outputs
- `generate_scada_dataset.py`, `wellhead_scada_2month_telemetry.csv` — 86,400-minute ESP/SCADA telemetry generator and dataset
- `case_study_sim.py`, `generate_case_study_datasets.py`, `case_studies/`, `test_case_sims.py` — Incident Replay Lab simulation datasets and tests
- `report_figures/`, `generate_report_figures.py` — Architecture, benchmark, and replay plots
- `SECURITY.md` — Security reporting notes
- `LICENSE` — [MIT License](LICENSE)

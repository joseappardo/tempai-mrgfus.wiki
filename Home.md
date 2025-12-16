# Welcome to the TempAI MRgFUS Wiki

TempAI MRgFUS is a **local Gradio-based application** designed to support **MR-guided Focused Ultrasound (MRgFUS)** procedures by estimating peak average temperature from sonication and skull-related parameters, and by logging executed sonications for retrospective analysis.

> **Disclaimer**  
> Research / engineering tool only.  
> Not validated for clinical decision making.  
> Not a medical device.

## Overview

TempAI MRgFUS focuses on **thermal efficiency–aware planning**, moving beyond single-parameter heuristics (e.g., SDR alone) by incorporating:

- Acoustic power, duration, and energy
- Skull-related parameters
- Data-driven temperature estimation
- Regime-dependent uncertainty

The application is designed to run **fully offline**, locally, without external services.

**TempAI Dashboard**
<img width="999" height="740" alt="Screenshot 2025-12-16 at 15 04 58" src="https://github.com/user-attachments/assets/baa93b91-b105-4d58-b12a-0ce0d3d5023d" />

## Key Features

- Peak average temperature prediction (Non-Linear and Linear models)
- Uncertainty bands based on MAE by temperature regime
- Temperature trajectories across durations
- Inverse planning (required power to reach target temperature)
- Sonication logging with prediction error
- Local CSV and PNG export
- Safe local shutdown (no orphan processes)

## Installation

### System Requirements
- macOS / Linux / Windows
- Python 3.10 recommended
- Conda recommended (pip supported)

### Installation with Conda (Recommended)

```bash
git clone https://github.com/<USER>/tempai-mrgfus.git
cd tempai-mrgfus
conda env create -f environment.yml
conda activate tempai-mrgfus
python app/tempai_advmodel_local.py
```

The application will open automatically at:
> http://127.0.0.1:7860

### Installation with pip / virtualenv
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app/tempai_advmodel_local.py
```

## Models
Model files are included in the repository.
```bash
models/
  tempai_minimal_gbr.joblib
  tempai_minimal_linreg.joblib
```
These models were trained using cross-validated procedures and quality-controlled datasets.

## Running the Application

The interface consists of three main areas:

1. **Control panel** (model and parameters)
<img width="449" height="633" alt="Screenshot 2025-12-16 at 15 05 59" src="https://github.com/user-attachments/assets/64b8edec-69a8-43c4-ad93-5753f7fd32db" />

2. **Prediction card** (temperature + uncertainty)
<img width="457" height="415" alt="Screenshot 2025-12-16 at 15 06 18" src="https://github.com/user-attachments/assets/83d8b146-cefc-4ed7-a4d3-f348d7f92c76" />

3. **Trajectory plot and target planner**
<img width="657" height="731" alt="Screenshot 2025-12-16 at 15 06 46" src="https://github.com/user-attachments/assets/2a272e3b-307a-4923-aa1c-49753f943982" />

## Temperature Prediction

The prediction card displays:

- Predicted peak average temperature
- Regime-dependent uncertainty (± MAE)
- Effective acoustic energy (kJ)

Example:
56.2 °C (± 1.8 °C)
Energy = 2.35 kJ

Uncertainty is **temperature-regime aware**, not global.

## Trajectory Visualization

Temperature trajectories are computed for multiple durations and update automatically when parameters change.

Options include:

- X-axis: **Energy (kJ)** or **Power (W)**
- Trajectories: **Raw model** or **logarithmic smooth fit**

**Raw trajectories with Energy on X-axis**
<img width="651" height="437" alt="Screenshot 2025-12-16 at 15 07 35" src="https://github.com/user-attachments/assets/aa0c5031-8aea-47fc-ba62-fcb41c1c4b48" />

**Raw trajectories with Power on X-axis**
<img width="654" height="442" alt="Screenshot 2025-12-16 at 15 07 20" src="https://github.com/user-attachments/assets/6c1a052a-cf3c-412b-97e3-5dd316a0d9fa" />

## Target Planner

A table reports the required acoustic power to reach:

- 50 °C
- 55 °C
- 60 °C

for each tested duration.

If a target is unreachable within configured bounds, `"NA"` is displayed.

## Sonication Logging

Executed sonications can be logged with:

- Timestamp
- Sonication ID
- Power, duration, energy
- Predicted temperature
- Real peak average temperature
- Prediction error (Real − Predicted)

**Sonication log table**
<img width="1189" height="298" alt="Screenshot 2025-12-16 at 15 08 30" src="https://github.com/user-attachments/assets/6fa1df7c-9a4a-4456-8b90-a528a94321b2" />

## Save & Exit

The **Save & Exit** action:

- Exports CSV and PNG summaries to `treatmentlogs/`
- Safely terminates the local Gradio server
- Prevents orphan Python processes

## Versioning

- `v0.x.y-beta`: active development
- API, UI, and logging format may change
- Not yet clinically validated

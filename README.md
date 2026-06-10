# CS261 — Data Privacy & Analysis

Coursework exploring data-privacy techniques and applied data analysis.

## Contents

- **`Randomized_Response_with_1_coin.ipynb`** — implements the *randomized response* mechanism,
  a foundational differential-privacy technique that lets individuals answer sensitive questions
  while preserving plausible deniability, and analyzes how the privacy/accuracy trade-off behaves.
- **`PulseOx Project.ipynb`** — analysis of pulse-oximeter sensor data (`pulse_oximeter_data.xlsx`).

## Running

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
jupyter notebook
```

# Quantum Sonar Simulator

A Jupyter notebook modeling Battleship-style target search with multi-target Grover search. It compares ideal Qiskit Aer simulations with optional IBM Quantum hardware runs.

## Setup

Requires Python and Jupyter. From the project directory:

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter notebook Quantum_Sonar_Simulator.ipynb
```

Keep the `sprites/` folder and the `requirements.txt` file inside the directory with the Jupyter notebook. Hardware comparison is optional and requires IBM Quantum Composer access.

## Hypothesis

Grover amplification should make hidden ship cells more likely to appear among the leading measurements on an ideal simulator. Hardware noise is expected to reduce accuracy, particularly for deeper circuits.

## Rules

- Each run randomly places a horizontal or vertical ship of 1–3 cells on a 2×2, 3×3, or 4×4 board.
- The notebook samples 1,024 circuit shots and selects up to three distinct, highest-probability candidates as sonar pings.
- Pinging stops once all ship cells are found or the three-ping budget is used.

## Expected results

The notebook visualizes the board, measurement probabilities, pings, and quantum circuits, and supports comparing simulator and hardware counts. Ship placement and measured counts vary between runs; no particular coordinates or hit outcome is guaranteed.

## Saved Results & Findings

Pre-executed hardware benchmark runs across three IBM Heron r2 processors (`ibm_marrakesh`, `ibm_fez`, and `ibm_kingston`) and a full comparison against the hypothesis are archived in `Results/`:
- `Results/Findings_and_Hypothesis_Analysis.md` — Cross-run breakdown and NISQ noise threshold analysis.
- `Results/Composer_Scenarios/` — Locked PDF exports of each simulator vs. IBM Quantum Composer run.
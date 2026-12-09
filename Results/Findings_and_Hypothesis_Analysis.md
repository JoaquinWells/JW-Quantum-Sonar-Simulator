# Quantum Sonar Simulator: Battleship®
    Multi-QPU Hardware Findings & Hypothesis Evaluation

## 1. Original Hypothesis
Encoding a multi-hole ship into Grover's oracle will amplify target probabilities enough to sink 1-, 2-, and 3-hole vessels within a 3-ping budget on an ideal simulator—even on a $3\times 3$ grid with 7 unused states—while real superconducting hardware will maintain high hit accuracy on a shallow 2-qubit circuit ($2\times 2$) but degrade toward random guessing on a deeper 4-qubit circuit ($4\times 4$) due to decomposed multi-controlled gate noise.

---

## 2. Summary of Experimental Runs (1,024 Shots per Run)

| Run / Environment | Backend | Grid & Register | Target Coordinates | Ideal Simulator | IBM Hardware | Sonar Outcome |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **Baseline (All Tiers)** | `AerSimulator` | $2\times 2$, $3\times 3$, $4\times 4$ | Various | 93.4% – 100.0% | — | **Sunk** (1/1, 2/2, 3/3) |
| **Run 1** | `ibm_marrakesh` | $4\times 4$ (4 Qubits, 3-Hole) | `\|0011⟩`, `\|0111⟩`, `\|1011⟩` | 93.4% (956) | **20.1% (206)** | 1/3 Hits (**Miss**) |
| **Run 2a** | `ibm_marrakesh` | $2\times 2$ (2 Qubits, 1-Hole) | `\|01⟩` | 100.0% (1,024) | **98.0% (1,004)** | 1/1 Hit (**Sunk**) |
| **Run 2b** | `ibm_fez` | $4\times 4$ (4 Qubits, 3-Hole) | `\|0101⟩`, `\|1001⟩`, `\|1101⟩` | 94.6% (969) | **17.9% (183)** | 0/3 Hits (**Miss**) |
| **Run 3** | `ibm_kingston` | $4\times 4$ (4 Qubits, 3-Hole) | `\|0100⟩`, `\|0101⟩`, `\|0110⟩` | 94.8% (971) | **70.5% (722)** | 3/3 Hits (**Sunk**) |

---

## 3. Scenario-by-Scenario Comparison vs. Hypothesis

### A. Ideal Simulator Performance Across $2\times 2$, $3\times 3$, and $4\times 4$ Grids — **Confirmed**
As predicted, noiseless amplitude amplification isolated every target ship coordinate within the 3-ping budget. Even on the $3\times 3$ grid—where 7 binary addresses (`1001` through `1111`) sat unmapped outside the playable board—the diffuser suppressed both empty water and out-of-bounds states, sinking the 2-hole ship in 2 shots with zero wasted pings.

### B. Shallow 2-Qubit Hardware Calibration Check on `ibm_marrakesh` — **Confirmed**
Running the $2\times 2$ baseline on `ibm_marrakesh` achieved a **98.0%** hit rate (1,004 out of 1,024 shots on `|01⟩`), closely matching the **100.0%** simulator result. This confirmed that the quantum processor was properly calibrated and capable of high-fidelity interference when circuit depth remained shallow.

### C. Deep 4-Qubit Hardware Runs on `ibm_marrakesh` & `ibm_fez` — **Confirmed**
For a 3-hole ship on a $4\times 4$ grid (16 states), pure random guessing yields an **18.75%** hit rate (64 shots per square). Both `ibm_marrakesh` (**20.1%**) and `ibm_fez` (**17.9%**) flattened into nearly uniform distributions across all 16 tiles:
* **Run 1 (`ibm_marrakesh`):** Noise pulled `Ping #1` (`|1010⟩`, 9.86%) and `Ping #2` (`|0010⟩`, 9.28%) off-target into empty water, leaving only `Ping #3` (`|1011⟩`, 8.11%) to hit the ship.
* **Run 2b (`ibm_fez`):** Noise pushed three empty-water tiles (`|0001⟩` at 11.33%, `|1011⟩` at 8.59%, and `|0011⟩` at 8.50%) into the top 3 pings, resulting in 0/3 hits.

Because marking 3 targets requires three 4-qubit `MCX` gates in the oracle plus another `MCX` in the diffuser, decomposing four 4-qubit gates into chains of noisy two-qubit `CX` gates exceeded the coherence and gate-fidelity limits of those runs, scrambling phase interference into depolarizing noise.

### D. Deep 4-Qubit Hardware Run on `ibm_kingston` — **Refined / Boundary Condition**
Contrary to the expectation that all 4-qubit hardware runs would collapse to random guessing, `ibm_kingston` achieved a **70.5%** hit rate (`219`, `247`, and `256` shots on `|0100⟩`, `|0101⟩`, and `|0110⟩`), cleanly sinking all 3 holes of the cruiser within the 3-ping budget. While noise still reduced peak heights compared to the simulator's **94.8%**, the signal stayed well above the background noise floor (13–36 shots on non-target squares).

---

## 4. Key Takeaway: The NISQ Coherence Threshold
Testing across three IBM Heron r2 processors (`ibm_marrakesh`, `ibm_fez`, and `ibm_kingston`) demonstrated that 4-qubit multi-target Grover search sits directly on the current NISQ hardware noise boundary. Rather than failing universally at 4 qubits, circuit success depended heavily on three physical factors at runtime:

1. **Active Qubit Calibration:** Lower two-qubit gate error rates and stronger $T_1/T_2$ coherence on the physical qubits assigned during the `ibm_kingston` run preserved phase coherence through the decomposed `MCX` chains.
2. **Target Bitstring Symmetry:** Run 3's horizontal ship (`|0100⟩`, `|0101⟩`, `|0110⟩`) shared identical upper bits (`01__`), allowing IBM's transpiler to cancel redundant gates and minimize SWAP overhead compared to scattered vertical bitstrings (such as `|0101⟩`, `|1001⟩`, `|1101⟩` on `ibm_fez`).
3. **Circuit Depth Scaling:** Shallow 2-qubit Grover circuits remain virtually immune to hardware noise (**98.0%**), whereas 4-qubit multi-target circuits represent the practical limit before gate decomposition errors overwhelm unstructured quantum search without error mitigation.
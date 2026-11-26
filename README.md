# CHSH Inequality on IBM Quantum

## Overview

The CHSH inequality is one of the most direct experimental tests of quantum mechanics versus classical physics. Formulated by Clauser, Horne, Shimony, and Holt in 1969, it asks a deceptively simple question: can the correlations between two distant particles be explained by shared classical information decided at the moment they were created? Quantum mechanics says no — and predicts correlations strong enough to exceed the mathematical bound that any classical theory must obey.

This project implements and runs the CHSH test on real IBM Quantum hardware, following the official IBM Quantum tutorial. It is organized in two notebooks that together tell a complete story: first validating the approach locally with a noisy simulator, then scaling the experiment to the full chip of a 156-qubit device.

---

## The Physics

Two qubits are prepared in the maximally entangled Bell state

$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$$

and each is measured in one of two bases, controlled by a single angle parameter $\theta$. This defines four Pauli correlators that combine into two CHSH witness operators:

$$\langle S_1 \rangle = \langle ZZ \rangle - \langle ZX \rangle + \langle XZ \rangle + \langle XX \rangle$$

$$\langle S_2 \rangle = \langle ZZ \rangle + \langle ZX \rangle - \langle XZ \rangle + \langle XX \rangle$$

Any theory based on local hidden variables must satisfy $|\langle S_i \rangle| \leq 2$. Quantum mechanics allows values up to $2\sqrt{2} \approx 2.83$, the Tsirelson bound. A measured value that falls in the band between 2 and $2\sqrt{2}$ constitutes a violation of the CHSH inequality and is direct evidence of quantum entanglement.

---

## Notebooks

### 1. Small Scale Simulator

**File:** `Notebooks/CHSH_Small_Scale_Simulator.ipynb`

The first notebook builds the CHSH circuit with a single parameterized rotation $R_Y(\theta)$ on one qubit of a Bell pair. It sweeps 21 values of $\theta$ from $0$ to $2\pi$ and evaluates both CHSH witnesses using `EstimatorV2`. To exercise the full hardware-execution workflow without consuming real quantum credits, the circuit is transpiled against `FakeManilaV2`, a 5-qubit noise model derived from real IBM Quantum calibration data, and simulated locally with Qiskit Aer.

The result confirms the expected sinusoidal behaviour. The witnesses reach peaks well above the classical bound of $\pm 2$, falling just short of the Tsirelson bound due to simulated gate and readout noise.

![CHSH witnesses from local noisy simulator](Images/chsh_aersimulator.png)

The grey bands mark the region between the classical and Tsirelson bounds. Data points that enter those bands constitute violations of the CHSH inequality. The simulator already shows clear violations across much of the $\theta$ sweep, validating the workflow before submitting to real hardware.

---

### 2. Large Scale Hardware Experiment

**File:** `Notebooks/CHSH_Large_Scale_Simulator.ipynb`

The second notebook turns the CHSH test into a device-wide entanglement benchmark. Rather than testing a single qubit pair, it tiles the entire backend with as many disjoint Bell pairs as the chip's connectivity allows, determined by a greedy matching of the coupling map. Every pair runs its own independent CHSH sub-circuit in a single job, all in parallel.

On `ibm_fez`, a 156-qubit Eagle r3 processor, this yields 64 simultaneous Bell pairs using 128 of the available qubits. The experiment submits a single job with 21 parameter values and 128 observables, one CHSH witness per pair per observable.

The results are striking: **all 64 pairs violated the CHSH inequality**, with a mean peak witness of 2.80 — within 1% of the theoretical maximum. The thin lines in the plot below show individual pair results; the bold lines are the cross-chip mean.

![CHSH witnesses for 64 parallel Bell pairs on ibm_fez](Images/chsh_large_scale.png)

The consistency across the entire chip demonstrates that high-quality entanglement is not confined to a few carefully chosen pairs but is reliably available device-wide under realistic operating conditions, including crosstalk and parallel-gate errors from neighboring circuits.

---

## Project Structure

```
Qiskit-CHSHInequality/
├── Notebooks/
│   ├── CHSH_Small_Scale_Simulator.ipynb   # Local noisy simulation
│   └── CHSH_Large_Scale_Simulator.ipynb   # Full-chip hardware experiment
├── Images/
│   ├── chsh_aersimulator.png              # Simulator results plot
│   └── chsh_large_scale.png              # Hardware results plot
├── requirements.txt
└── .gitignore
```

---

## Setup

**1. Create and activate the virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Configure IBM Quantum credentials**

Create a `.env` file in the project root:

```
QISKIT_API_KEY=your_ibm_quantum_api_token
FREE_INSTANCE_CRN=your_instance_crn
```

Your API token and instance CRN are available at [quantum.cloud.ibm.com](https://quantum.cloud.ibm.com) under Account settings.

**4. Run the notebooks**

Open the notebooks in VS Code or JupyterLab with the `venv` kernel selected, and run all cells in order.

---

## Key Dependencies

| Package | Role |
|---|---|
| `qiskit` | Quantum circuit construction and transpilation |
| `qiskit-ibm-runtime` | IBM Quantum backend access and `EstimatorV2` primitive |
| `qiskit-aer` | Local noisy simulation with fake backends |
| `numpy` | Numerical processing of expectation values |
| `matplotlib` | Plotting CHSH witnesses |
| `python-dotenv` | Secure credential loading from `.env` |

---

## References

- J. F. Clauser, M. A. Horne, A. Shimony, R. A. Holt, *Proposed Experiment to Test Local Hidden-Variable Theories*, PRL 23, 880 (1969)
- B. S. Tsirelson, *Quantum Generalizations of Bell's Inequality*, Letters in Mathematical Physics 4, 93 (1980)
- IBM Quantum Tutorial: [CHSH Inequality](https://quantum.cloud.ibm.com/docs/en/tutorials/chsh-inequality)

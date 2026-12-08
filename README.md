# partial-qec

Simulation code and data for a two-qubit H2 case study of the NISQ-to-early-fault-tolerant transition: how encoding in the [[5,1,3]] code, concatenation depth, and probabilistic error cancellation (PEC) change (i) the energy a fixed VQE circuit returns and (ii) the parameters an optimizer finds.

Accompanies the manuscript “Logical Encoding, Error Mitigation, and Optimization in Variational Eigensolvers: A Two-Qubit H2 Case Study of the NISQ-to-Early-Fault-Tolerant Transition” (Y. Gan, Y. Li, Y. Yu, J. Cheng, G. Li, Z. Wu, Z. Zimborás, V. S. Batista, J. Liu). The manuscript itself is in this repository as [`Partial_Quantum_Error_Correction_h2.pdf`](Partial_Quantum_Error_Correction_h2.pdf).

## Contents

| File | What it is |
| --- | --- |
| `Partial_Quantum_Error_Correction_h2.pdf` | The manuscript itself: 24 pages, dated 8 December 2026. |
| `reproduce_vqe_logical_encoding.ipynb` | Main notebook. Regenerates every figure and table of the study. |
| `crosscheck_reduction_gate_level.ipynb` | Independent notebook. Validates the logical reduction the main notebook relies on against a literal 19-qubit gate-level simulation. |
| `pqec_h2_archive.zip` | Frozen archive: both notebooks, the `FULL`-profile figures and tables, frozen parameters, raw evaluation records, checkpoints, and `SHA256SUMS.txt`. |

Both notebooks are self-contained, fully seeded, and run top to bottom in Colab or Jupyter.

## 1. `reproduce_vqe_logical_encoding.ipynb` — the main study

Simulates VQE for a two-qubit molecular Hamiltonian with the ansatz `U(θ) = [Ry(θ2) ⊗ Ry(θ3)] CX01 [Ry(θ0) ⊗ Ry(θ1)] X0`, which reaches the exact ground state of the odd-parity H2 model, and compares unencoded execution against execution encoded in the [[5,1,3]] code.

**Blocks**

- **Hamiltonian.** H2/STO-3G in a (2e,2o) space, which reduces exactly to two qubits. Also `lih`, `lih_full`, or any custom two-qubit Pauli Hamiltonian.
- **Logical channel.** Enumerates all 1024 five-qubit Paulis, builds the syndrome decoder, and verifies the logical depolarizing polynomial and its fixed point λ_th = 1 − √6/3 ≈ 0.1835.
- **Orders of the bias.** Energy and gradient biases scale as the first power of λ_C unencoded and the second power encoded, with a floor set by pre-encoding noise.
- **Noise sweep (SPSA).** Paired training runs across seven noise strengths, splitting the outcome into *execution bias* (what the noisy circuit adds at fixed parameters) and *learned-state error* (how good the parameters are, evaluated without noise).
- **Optimizer controls.** Fixed-budget and tuned-with-random-starts protocols, plus a tuning-seed robustness study, testing whether the learned-state effect survives changes to the stopping rule, step size, and starting point.
- **Concatenation depth.** At a fixed qubit×shot budget, when a second level pays off: discovery heat map, predeclared confirmation cells, a semi-empirical break-even rule, and a repeat-until-success variant in which the 1/16 injection acceptance is paid in time rather than in shots.
- **Protection ladder and PEC.** Unencoded PEC across bond lengths at nominal hardware rates, then partial versus full protection at 20× rates, with exact population moments and the Γ² sampling overheads.
- **Sensitivities.** Pre-encoding rotation noise, noisy syndrome extraction and logical CX faults, and a mis-characterized PEC inverse.
- **Self-checks.** Numerical identities that halt the notebook if a simulator is wrong.

**Profiles.** `SMOKE` (about 1 minute), `FAST` (tens of minutes), `FULL` (several hours). Expensive blocks are checkpointed, and checkpoints are keyed on the settings, so changing the profile or model never reuses stale data.

**Modeling assumptions.** Syndrome extraction, decoding, and the logical CX are ideal; noise is depolarizing; PEC is given the exact channel, which is a best case for mitigation. Encoded circuits are simulated through an exact reduction to a 4×4 logical density matrix rather than at the gate level — which is what the second notebook checks.

**Nominal hardware rates.** p1 = 7.05e-5 and p2 = 1.5e-3, derived from the H2-1 average gate infidelities on Quantinuum’s Performance Validation page (accessed 7 December 2026) through p = (d+1)/d · r.

## 2. `crosscheck_reduction_gate_level.ipynb` — validating the reduction

The main notebook never simulates the 19 physical qubits; it evolves a 4×4 logical density matrix through collapsed logical channels. This notebook tests that shortcut against a literal gate-level simulation.

**The gate-level model.** Nineteen qubits: two five-qubit data blocks, one five-qubit resource block, and four syndrome ancillas, held as a 2^19-amplitude statevector. Each Rz is applied by postselected rotation-state injection, with acceptance 1/2 per injection and 1/16 for four. After every protected Clifford each of the five physical qubits of that block suffers independent depolarizing noise; the four stabilizers are then measured with the ancillas and the unique weight-≤1 correction is applied.

**Two comparisons**

1. **Trajectory level.** For sampled fault patterns, the final logical state of the 19-qubit simulation must match a logical Pauli-frame description to numerical precision, the ancilla-measured syndromes must equal the classical syndromes of the sampled faults, and the measured acceptance must be exactly 1/16.
2. **Statistical level, 84 cells.** Seven noise strengths × 2 execution modes × 2 frozen parameter vectors × 3 seed pairs. Many independent physical-fault trajectories per cell are averaged and compared with the exact conditional energy of the reduced model. If the reduction is exact, the standardized residuals z have root-mean-square close to 1 and mean close to 0.

**What it covers.** The collapse of the four protected Cliffords into one logical depolarizing channel, the decoder, the conversion of pre-encoding noise into a level-independent logical error, the 1/16 acceptance, and the interplay of these with the logical circuit.

**What it does not.** Level one only; concatenated blocks (25 qubits) are not simulated. It also cannot test the assumptions the two descriptions share, such as ideal extraction and an ideal logical CX. It tests the algebra of the reduction, not the realism of the noise model.

**Profiles.** `SMOKE` (about 1 minute), `FAST` (about 5 minutes), `FULL` (about 20 minutes).

## Running

```
pip install numpy scipy pandas matplotlib pyscf
```

Python 3.9+. Open either notebook, set `PROFILE` in the settings cell, and run all cells. Outputs are written to `outputs/<model>_<profile>/figures` and `.../tables` as PDF, PNG, CSV, and LaTeX. PySCF installs automatically in Colab and is needed only for the molecular Hamiltonians; `H_SOURCE = 'custom'` takes Pauli coefficients directly. All randomness is seeded, so reruns reproduce every number.

To skip the expensive blocks, copy the checkpoints from `data/raw_checkpoints_pickle/` in the archive into `outputs/h2_FULL/cache/`. **Python pickles can execute code when loaded; load them only if you trust this archive.** The CSV and JSON files in the archive carry the same information in an open format.

Sampled-optimizer results (the SPSA learned-state comparisons and the tuned-step controls) depend on the random-number stream and can differ slightly between numerical environments. The exact-moment results (protection ladder, sensitivities, cross-check) are deterministic.

## License

- **Code** (the two notebooks, `reproduce_vqe_logical_encoding.ipynb` and `crosscheck_reduction_gate_level.ipynb`): MIT License, see [`LICENSE`](LICENSE).
- **Data, figures, and tables** (the CSV, JSON, and figure files in `pqec_h2_archive.zip`): Creative Commons Attribution 4.0 International (CC BY 4.0), see [`LICENSE-data`](LICENSE-data).
- **Manuscript** (`Partial_Quantum_Error_Correction_h2.pdf`): not covered by either license. All rights are reserved by its authors pending publication.

The archive's own `README.md` and `CITATION.cff` still carry a license placeholder from before this repository existed; the terms above apply.

## Citing

See `CITATION.cff` inside the archive. The archive is deposited on Zenodo under DOI [10.5281/zenodo.24983892](https://doi.org/10.5281/zenodo.24983892); the link resolves once that record is published. The journal reference has not been assigned yet.

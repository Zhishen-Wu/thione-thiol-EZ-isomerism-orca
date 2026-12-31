# thione-thiol-EZ-isomerism-orca
Zhishen-Wu/ORCA-calculations-wB97X-D4-DLPNO-CCSD-T-UKS-TD-DFT-and-reproduction-data-for-the-thioazoxime-th
# Thione–Thiol E/Z Isomerism & Solvation — ORCA Reproduction Data

**Repository:** `Zhishen-Wu/thione-thiol-EZ-isomerism-orca`  
**Study:** ORCA 5 calculations supporting *Solvent-Modulated Thione–Thiol Tautomerism and Vertical Excitations in a Thioazoxime Heterocycle*: gas-phase geometry optimizations and harmonic frequency analyses at ωB97X-D4/def2-SVP, SMD single-point energies at ωB97X-D4/def2-TZVP (chloroform, DMSO, ethanol, acetonitrile, and water), DLPNO-CCSD(T)/def2-TZVP benchmarks, and UKS TD-DFT vertical excitations in DMSO for the α-oxime imidazolyl-diazene-carbothioamide system (#1, #3, #5, #7, and #10).

## Contents

- Complete reproduction bundle (`.zip` with ORCA 5 `.inp`/`.out` pairs for #1, #3, #5, #7, and #10):
  - Gas-phase ωB97X-D4/def2-SVP optimizations and harmonic frequency checks
  - ωB97X-D4/def2-TZVP(SMD) single-point energies in chloroform, DMSO, ethanol, acetonitrile, and water
  - DLPNO-CCSD(T)/def2-TZVP benchmark single points (ethanol and water)
  - UKS TD-DFT (ωB97X-D4/def2-TZVP, SMD-DMSO) vertical excitation outputs
  - Calculation timeline and file archive for independent re-computation

- Root-level `*.inp` files  
  Early-stage PBEh-3c, ωB97X-D4/def2-SVP-D3BJ, and RHF-SCF screening inputs, retaining their provisional working-label filenames, kept for provenance.

## Nomenclature Note

The labels `#1`, `#3`, `#5`, `#7`, and `#10` are working identifiers introduced during the initial phase of this study and were paired with provisional descriptors such as *thione*, *thiol*, and E/Z geometry to distinguish stationary minima. These labels and short descriptors were used in early input filenames and are **not** formal IUPAC names; the corresponding systematic names are reported in Section 2 of the manuscript, which should be regarded as authoritative for final assignments.

## Reproducibility

All calculations were run with **ORCA 5.0.0** on **Linux** using **self-funded, paid compute resources** on the **Beikun Cloud Supercomputing Platform** (operated by **Shenzhen Beikun Cloud Computing Co., Ltd.**, Shenzhen, China). No external funding, institutional support, or third-party assistance was received for this work. Input decks, output logs, and timestamps are archived verbatim so reviewers can re-run the calculations without regenerating starting geometries. Harmonic frequency analyses confirm the absence of imaginary modes for every reported minimum.

## Citation / Contact

Zhishen Wu — sole author; independent computational chemistry research, self-funded with no external sponsorship.  
For questions regarding reproduction, please open an issue in this repository.

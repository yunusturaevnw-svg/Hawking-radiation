# Massive fermion Hawking radiation from Kerr primordial black holes

Code and data for the paper **"Massive fermion Hawking radiation from Kerr primordial black holes: Greybody factors and positron constraints"** by J. Rayimbaev, Y. Turaev, C. Zhou, B. Ahmedov and K. Saparov.

The code computes greybody factors and emission rates of a massive Dirac field on the Kerr background, and uses them to correct the 511 keV positron limit on primordial black holes.

## Download

All files are in [massive_fermion_kerr_for_github.zip](massive_fermion_kerr_for_github.zip). After unpacking, work inside the `PRD_massive_fermion_Kerr/` folder. A detailed description of every script and output file is given in the `README.md` inside that folder (the manuscript files it mentions are not part of the archive).

## Contents of the archive

| Files | Description |
|---|---|
| `kerr_dirac.py` | Main solver: angular eigenvalues, radial integration, transmission probabilities and spectra |
| `indep_solver.py` | Independent radial solver used as a cross-check |
| `massive_fields.py`, `greybody_solver.py` | Schwarzschild solvers used for validation |
| `teukolsky.py` | Teukolsky solver for the massless spin-1/2 field on Kerr (validation) |
| `validate*.py`, `step_test.py`, `conv_extremal.py`, `schw_*.py` | Validation and convergence tests |
| `run_map.py`, `run_modes.py`, `analysis_map.py`, `modes_analysis.py` | Production runs and analysis |
| `inflight.py`, `lognormal.py`, `threshold_table.py`, `near_extremal_modes.py` | Additional calculations |
| `make_figures.py`, `fig_*.pdf` | Figure script and figures |
| `*.json`, `map_ratios.csv` | Numerical results |

## Quick start

Units in the code are G = c = hbar = M = 1.

```bash
unzip massive_fermion_kerr_for_github.zip
cd PRD_massive_fermion_Kerr
pip install -r requirements.txt
python validate.py
python make_figures.py
```

`make_figures.py` draws the figures from the result files included in the archive. The commands for recomputing all results, with approximate run times, are listed in the inner `README.md`.

## External data

The published 511 keV limit of De la Torre Luque, Koechler and Balaji (Phys. Rev. D 110, 123022, 2024; Erratum 112, 109904, 2025) is taken from [PBHbounds](https://github.com/bradkav/PBHbounds).

## License

The code is released under the MIT License (see `LICENSE` in the archive). The PBHbounds data are also under the MIT License (see `LICENSE_PBHbounds.txt`).

# Machine-Learning Prediction of Solvation Free Energy

This repository accompanies Alida Chittolina's 2026 MSc dissertation at Queen Mary University of London:

*Machine-Learning Prediction of Solvation Free Energy: Fingerprints, Physicochemical Descriptors, and Molecular Graph Networks*.

## Journal article: data and code

The work was developed into the article *Split Protocol Determines the Apparent Ranking of Molecular Representations for Solvation Free Energy Prediction* (A. Chittolina, M. Anselmi and D. Di Tommaso). The data and code of the article are archived on Zenodo:

- Data (CC BY-SA 4.0): https://doi.org/10.5281/zenodo.25192557
- Code (MIT): https://doi.org/10.5281/zenodo.25195079

Use the Zenodo records to reproduce the article. This repository keeps the MSc dissertation material.

## Project overview

The project investigates how molecular representation and evaluation protocol affect machine-learning predictions of solvation free energy. It compares:

1. 2048-bit Morgan fingerprints.
2. RDKit physicochemical descriptors.
3. Three-dimensional molecular graphs using ALIGNN and a molecular graph transformer (MGT).

The models were examined using fixed-random, entity-disjoint, scaffold-disjoint, and water-holdout evaluations. A separate density-functional-theory comparison used Gaussian 16, M05-2X, and the SMD water model.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_fingerprint_models.ipynb
│   ├── 02_descriptor_models.ipynb
│   └── 03_graph_models.ipynb
└── data/
    ├── SAMPL.csv
    ├── ML_Gibbs_Full_Database.csv
    ├── DATA_SOURCES.md
    └── dft/
        ├── dft_summary_59_solutes.csv
        └── dft_energy_components_55.csv
```

## Notebooks

- `01_fingerprint_models.ipynb`: aqueous SAMPL baseline using Morgan fingerprints and classical regression.
- `02_descriptor_models.ipynb`: fingerprint and RDKit-descriptor results, including entity-disjoint and water-holdout comparisons.
- `03_graph_models.ipynb`: preparation and evaluation of ALIGNN and MGT molecular-graph models.

Notebook outputs and execution counts were cleared to produce a compact, privacy-safe public repository. Some graph-training sections refer to HPC, prediction, split, or model artefacts that are not included in this compact release; the notebook retains the methodology and reported results.

## Data

- `SAMPL.csv`: 642 aqueous molecules with SMILES, experimental hydration free energies, and calculated reference values.
- `ML_Gibbs_Full_Database.csv`: 6,239 solute-solvent pairs, molecular identifiers, solvent classes, paired RDKit descriptors, and the `dG` target.
- `dft_summary_59_solutes.csv`: for all 59 calculated solutes, gas- and water-phase Gibbs energies, the DFT hydration free energy, frequency checks, audit status, and whether the solute is in the 55-solute benchmark.
- `dft_energy_components_55.csv`: for the 55 benchmark solutes, the energy components, the experimental value, the error, and a check that each optimized structure matches its SMILES.

Sources and licence of the data files: see `data/DATA_SOURCES.md`. `ML_Gibbs_Full_Database.csv` contains Solv@TUM data and is shared under CC BY-SA 4.0.

The DFT hydration free energy was calculated as:

```text
Delta G_solv = (G_SMD,water - G_gas) × 627.509474
```

The DFT/model comparison uses the 55 solutes that pass the audit. `dft_summary_59_solutes.csv` keeps the 4 solutes that were not accepted, so that the audit decisions remain transparent.

**Correction (December 2026).** In seven of the original Gaussian inputs the structure was a different isomer from the intended solute (for example acenaphthene instead of fluorene and isoquinoline instead of quinoline). The seven solutes were recalculated with the correct structures, and the tables above contain the corrected values. They replace `dft_summary_20260724.csv` and `dft_file_audit_20260724.csv`, which are still in the git history. DFT values for these seven solutes in the MSc dissertation come from the earlier, incorrect structures.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Graph-model execution may additionally require compatible CUDA builds of PyTorch and DGL, ALIGNN, the MGT implementation used in the project, and suitable GPU resources.

## Citation

Alida Chittolina, *Machine-Learning Prediction of Solvation Free Energy: Fingerprints, Physicochemical Descriptors, and Molecular Graph Networks*, MSc dissertation, Queen Mary University of London, 2026.

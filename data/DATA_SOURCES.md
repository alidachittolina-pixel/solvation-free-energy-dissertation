# Data sources and licence

## ML_Gibbs_Full_Database.csv

This file is taken from version 1 of the ΔG-RDKit database
(https://doi.org/10.5281/zenodo.8121619). The database combines experimental solvation free
energies from two sources:

- FreeSolv: D. L. Mobley and J. P. Guthrie, J. Comput.-Aided Mol. Des. 2014, 28, 711–720,
  https://doi.org/10.1007/s10822-014-9747-x
- Solv@TUM: https://doi.org/10.14459/2018mp1452571, licensed under the Creative Commons
  Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0)

Because it contains Solv@TUM data, `ML_Gibbs_Full_Database.csv` is shared under CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/). If you reuse it, cite the sources above and keep
the same licence.

## SAMPL.csv

The 642 aqueous molecules and their experimental hydration free energies come from FreeSolv
(reference above).

## data/dft/

The DFT tables are original to this work (Gaussian 16, M05-2X/6-31+G(d,p), SMD water). The
Gaussian input and output files are in the Zenodo data record listed in the main README.

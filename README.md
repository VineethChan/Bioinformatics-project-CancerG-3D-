# Bioinformatics project (CancerG-3D)

An R script that takes a human gene symbol and shows its predicted protein structure as an interactive 3D model. Built February to April 2025 as a team project at the University of Rhode Island.

`Gene name to Visualization.R` (Vineeth Chandrapu, April 2025) works in three steps:

1. `get_uniprot_id()` queries Ensembl through `biomaRt` for the gene's UniProt IDs, and the script uses the first non-empty one.
2. `download_alphafold_pdb()` downloads that protein's AlphaFold DB v4 model as a PDB file.
3. `visualize_with_r3dmol()` draws a spinning cartoon model with `r3dmol`. `bio3d` reads the PDB and prints a summary.

To use another gene, replace `TP53` in the script and run it in RStudio. It installs missing packages. The download URL points to the v4 files available in April 2025.

`Main.r` is the team's early outline. The other branches hold teammates' work on cancer effect sizes and amino acid distances. The commit history shows who wrote what.

# AssayBLAST-6310
Reproduction of the key features of AssayBLAST for BINF6310 at NEU\
Contains:\
 key figures reproduced from the original git repo\
 commands I ran on the HPC terminal\
 Map of results to figures:\
fig_bitscore_vs_score.pdf = figure 4\
blast_results_assay_details.tsv = table 3\
blast_results_assay_overview.tsv = table 2\
Figure 4 is still a raw file but was modified by Rina in Excel
Table 1 not included because it's marked as obsolete in the original file.
## Commands ran:
# Installing the necessary packages
```bash
conda create -n assayblast_paper "python=3.14" "blast=2.17.0" matplotlib numpy pandas seaborn scipy "biopython=1.85"
conda activate assayblast_paper
pip install "rnajena-sugar==1.1" "assay_blast==2.4"
```
# Creating the example result tables
```bash
assay_test -d .
assay_blast example_database.fasta -q example_queries.fasta --mismatch 2
assay_analyze blast_results.tsv --mismatch 2
```
# Comparison to AssayBlAST v1.0 (tables 4, 5)
```bash
git clone --branch v1.0 https://github.com/rnajena/AssayBLAST.git AssayBLASTv1
sed 's/evalue=100000/evalue=1000/g' AssayBLASTv1/assayBLAST.py > AssayBLASTv1/assayBLAST_e1k.py
python evaluation.py
```
# comparison with microarray assay (figure 3)
```bash
python assay_evaluation_prepare.py
cd assay
assay_blast -q primer_and_probe.fasta genomes.fasta
assay_analyze blast_results.tsv --distance 150
cd ..
python assay_evaluation_analyze.py
```

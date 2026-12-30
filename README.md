# Christopher William Lee

Bioinformatician working on clinical and population genomics. PhD candidate in Pharmaceutical
Sciences at UNICENTRO, Brazil, with a visiting period at the Max Planck Institute of Immunobiology
and Epigenetics in Freiburg. I build reproducible analysis code: pipelines, reports and databases
that someone other than me can run.

## What I am building

**[pgx-genotype-to-report](https://github.com/christopherwilliamlee/pgx-genotype-to-report)** ·
Python, PostgreSQL

Pharmacogenetics from genotypes to a finished report. It calls the diplotype and phenotype of each
pharmacogene from the CPIC tables, finds the drug recommendations that apply, matches every variant
to its ClinPGx clinical annotation, and writes two PDFs: one in plain language for the participant
and one for the clinician. The interesting part is calling diplotypes from *unphased* genotypes and
being explicit about what the assay could not read. The demo participants are fictional; this is
research code, not a clinical device.

**[cmecuttag-downstream](https://github.com/christopherwilliamlee/cmecuttag-downstream)** ·
Nextflow, R/Bioconductor

Downstream analysis of CUT&Tag peaks that target methylated DNA: where the peaks fall in the genome,
how they sit relative to CpG islands, and which gene sets they are enriched for, comparing groups of
samples. It ships synthetic test data with a signal planted on a known set of promoters, and the
test asserts that the workflow recovers that set in the cases and not in the controls. Runs under
Conda or Docker.

## Guias de bioinformática, em português

I write long-form guides in Portuguese at
**[christopherwilliamlee.github.io](https://christopherwilliamlee.github.io)** — Kraken2, QIIME 2,
bioBakery, Conda, Docker, Nextflow, Snakemake, Git, SRA-Tools, WSL, FastQC, MultiQC, Falco and
fastp — alongside *BIOINFO.EXE*, a visual introduction to the vocabulary of the field for people who
are starting out.

## Tools

Python · R · Bash · SQL and PostgreSQL · Nextflow · Snakemake · Docker · Conda/Mamba · Git

Applied to whole-exome and whole-genome sequencing, variant calling, annotation and interpretation,
pharmacogenetics, population genetics and metagenomics.

## Background

Biologist by training, MSc in Sciences (oncogenetics), now a PhD candidate in bioinformatics and
data science. Before the terminal came years at the bench: genotoxicity assays, Sanger sequencing,
MLPA and stem cell culture, at Itaipu Binacional, UNILA and the Itaipu Technological Park. That
history is why I care about how a result was produced, not only about the number at the end.

Languages: Portuguese (native), English, Spanish.

## Elsewhere

[Website](https://christopherwilliamlee.github.io) ·
[LinkedIn](https://www.linkedin.com/in/christopher-lee-390643197/) ·
[Lattes](http://lattes.cnpq.br/5196836637403621) ·
[Medium](https://medium.com/@krakenomics) ·
[@krakenomics on YouTube and Instagram](https://www.youtube.com/@krakenomics.oficial)

Open to collaborations, consulting and teaching.

# Blood–tumor clonotype sharing marks a cytotoxic circulating T-cell phenotype in Kaposi sarcoma

Analysis and figure-preparation code accompanying the manuscript with the above
title. This is a code-only release prepared on 8 December 2026.

## Downloads

- [Supplementary Code S1: figure preparation](Supplementary_Code_S1_code_only.zip)
  contains the R/Python figure scripts, recorded settings/session information,
  input schemas, and instructions for main Figures 1-5 and Figures S1-S9.
- [Supplementary Code S2: numerical analyses](Supplementary_Code_S2_code_only.zip)
  contains the RNA-composition and longitudinal-score R scripts, input schemas,
  and instructions.
- [SHA256 checksums](SHA256SUMS.txt) identify the two downloadable archives.

Extract each archive into its own directory and follow its README.md. The
analysis/plotting scripts are unchanged from the corresponding submission code
packages; the package documentation explains the narrower public contents.

## Data and reproducibility

Patient-linked numerical CSV inputs, cell-level scores, cell barcodes, TCR/CDR3
sequences, and original reference artwork are not included in this repository.
The input schemas contain filenames and column names, not patient records.
The public code therefore requires the original study inputs to reproduce the
manuscript's results and figures; it is not a self-contained data release.

The study's single-cell gene-expression and TCR sequencing data are deposited in
GSA-Human (CNCB-NGDC), accession **HRA022029**:
https://ngdc.cncb.ac.cn/gsa-human/browse/HRA022029

The sequencing record is currently under embargo and individual-level access
requires Data Access Committee approval. Requests for the derived numerical
inputs should be directed to the corresponding author identified in the
manuscript. This repository does not imply that those derived inputs are part
of the sequencing archive or are publicly downloadable.

## Software

- R 4.6.1; base R. Figure export uses Cairo and the recorded Arial font settings.
- Python with Pillow for the Figure 1 assembly script.

No manuscript text, patient-level datasets, or private reviewer-access links are
distributed in this repository. AI-use disclosures are provided in the manuscript.

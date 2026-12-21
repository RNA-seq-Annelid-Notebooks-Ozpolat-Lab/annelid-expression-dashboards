# Ribeiro Regeneration Expression Dashboard

> Ribeiro, R. P., Ponz-Segrelles, G., Bleidorn, C., & Aguado, M. T. (2019). Comparative transcriptomics in Syllidae (Annelida) indicates that posterior regeneration and regular growth are comparable, while anterior regeneration is a distinct process. *BMC Genomics, 20*, 855. https://doi.org/10.1186/s12864-019-6223-y

**Dashboard authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).
**Lab:** Özpolat Lab, Washington University in St. Louis. **Year:** 2026

Installation, quick start and how to cite the dashboards are in the [main README](../README.md).

## What this dashboard shows

Transcript expression in three regeneration conditions (Normal, Anterior regeneration, Posterior
regeneration) in two syllid annelids, *Syllis gracilis* and *Sphaerosyllis hystrix*, each with its
own de novo Trinity assembly. After picking a species, the dashboard shows bar charts, a
hierarchically clustered heatmap, and annotation lookups.

## What's in this folder

| File | What it is |
|---|---|
| `Regeneration_Expression_Dashboard.ipynb` | The dashboard notebook. |
| `Sgracilis_condition_gene_matrix.TMM.EXPR.matrix` | *Syllis gracilis* TMM-normalized expression matrix (309,576 genes x 3 conditions). |
| `Shystrix_condition_gene_matrix.TMM.EXPR.matrix` | *Sphaerosyllis hystrix* TMM-normalized expression matrix (179,841 genes x 3 conditions). |
| `Sgracilis_annotation_trimmed.csv.gz` | *S. gracilis* Trinotate functional annotation, pre-processed to gene level (see below). |
| `Shystrix_annotation_trimmed.csv.gz` | *S. hystrix* Trinotate functional annotation, pre-processed to gene level (see below). |

**Data source and changes.** The expression matrices and Trinotate annotation reports come from the
analysis in Ribeiro et al. 2019. Rannyele Passos Ribeiro, the study's first author, is a co-author of
this repository. Raw reads are at the NCBI Sequence Read Archive (BioProjects PRJNA517681 and
PRJNA517687), and the study's assemblies and differential-expression results are at
<https://github.com/rannypribeiro/Regeneration_transcriptomics>. The two `.TMM.EXPR.matrix` files
are included unchanged. The original Trinotate reports list one row per transcript (16 columns,
616 MB and 438 MB); each was collapsed to one row per gene (matching the expression matrix's
gene-level IDs, preferring an annotated isoform when one exists), its BLASTX best-hit field was
parsed to a plain description, and the result was gzip-compressed (under 1.5 MB combined).

## About the data

- **Generation.** Reads for each condition were mapped back to that species' own Trinity assembly,
  and gene-level counts were TMM-normalized. Each condition has a single value (no replicate
  columns to average).
- **Normalization.** TMM (trimmed mean of M-values) rescales each condition's library so a handful
  of very highly expressed transcripts cannot skew the comparison between conditions; it corrects
  for differences in sequencing depth and RNA composition.
- **Interpretation.** Values are relative transcript abundance for a gene in a condition, within that
  species' own assembly. *S. gracilis* and *S. hystrix* gene IDs are separate ID spaces and cannot be
  compared directly, so every step of the dashboard (gene picker, annotation, BLAST) works on one
  species at a time.

### Data cleaning rules applied

1. Gene IDs are standardized to strings. No duplicate gene IDs or missing values were found in
   either species' matrix.
2. Condition column names differ between species (*S. gracilis*: `PS_02_NORMAL_genes.results`,
   `PS_03_ANT_genes.results`, `PS_04_POST_genes.results`; *S. hystrix*: `PS_05_Normal`, `PS_06_ANT`,
   `PS_07_POST`). Both are mapped onto the same three condition labels (`Normal`,
   `Anterior_regen`, `Posterior_regen`) by case-insensitive matching.
3. Each species' Trinotate report lists one row per transcript. Rows are collapsed to one row per
   gene (matching the expression matrix's gene-level IDs), preferring an annotated isoform when one
   exists.

## Reference transcriptomes

The BLAST search uses each species' own de novo Trinity assembly from Ribeiro et al. (2019), cited
above (published as `.rar` archives at
<https://github.com/rannypribeiro/Regeneration_transcriptomics>).

## BLAST search settings

- **Databases:** `ribeiro2019_blast_db.zip` from the repository's [BLAST databases release](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1)
  (`blast_db/ribeiro_sgracilis` and `blast_db/ribeiro_shystrix`). Searches run against the species
  selected in the BLAST section. The databases were built after replacing the `|` in each Trinity
  header ID with `_` (BLAST reserves `|`), with `makeblastdb -dbtype nucl -parse_seqids`; the exact
  commands are in the comment at the top of the notebook's BLAST setup cell.
- **Search settings:** searches use **dc-megablast** (made for cross-species and moderately divergent
  sequences) and only report hits with an **E-value of 1e-5 or lower**, so every hit shown is a
  statistically significant match. Both are set by `BLAST_TASK` and `BLAST_EVALUE_CUTOFF` in the
  notebook's **⚙️ Settings** cell if you want a stricter or looser search.

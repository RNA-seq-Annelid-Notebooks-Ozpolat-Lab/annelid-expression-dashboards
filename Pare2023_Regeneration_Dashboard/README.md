# Paré Regeneration Expression Dashboard

> Paré, L., Bideau, L., Baduel, L., Dalle, C., Benchouaia, M., Schneider, S. Q., Laplane, L., Clément, Y., Vervoort, M., & Gazave, E. (2023). Transcriptomic landscape of posterior regeneration in the annelid *Platynereis dumerilii*. *BMC Genomics, 24*, 583. https://doi.org/10.1186/s12864-023-09602-z

**Dashboard authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).
**Lab:** Özpolat Lab, Washington University in St. Louis. **Year:** 2026

Installation, quick start and how to cite the dashboards are in the [main README](../README.md).

## What this dashboard shows

Transcript expression across six *Platynereis dumerilii* posterior-regeneration stages (0, 1, 2, 3
and 5 days post-amputation, plus a non-amputated control, NA), as bar charts, a hierarchically
clustered heatmap, functional annotation lookups, and each gene's differential-expression status
across the five sequential stage comparisons.

## What's in this folder

| File | What it is |
|---|---|
| `Regeneration_Expression_Dashboard.ipynb` | The dashboard notebook. |
| `tmm_expression_matrix.csv` | Master TMM-normalized expression matrix (119,737 genes x 15 samples). |
| `sample_metadata.csv` | Maps each sample column to its regeneration stage and replicate number. |
| `curated_marker_genes.csv` | Curated neurogenesis and stem-cell marker gene lists with the paper's own precomputed DEG calls. |
| `deg_all_comparisons.csv.gz` | Full differential-expression results table across all pairwise stage comparisons. |
| `gene_annotation_trinotate_trimmed.csv.gz` | Trinotate functional annotation, trimmed to the 2 columns the dashboard uses (see below). |

**Data source, license and changes.** All data files in this folder are derived from the
Additional files of Paré et al. 2023, published under the
[Creative Commons Attribution 4.0 license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
The originals are available from the article's Supplementary Information at
<https://doi.org/10.1186/s12864-023-09602-z>. We changed them as follows:

- `tmm_expression_matrix.csv`: Additional file 12 ("TMM" sheet) converted to CSV; values unchanged.
- `sample_metadata.csv`: our own table, built from the sample column names in Additional file 12.
- `curated_marker_genes.csv`: Additional file 18; the two marker sheets (neurogenesis, stem cell/GMP)
  combined into one table with single-row column names and a `category` column added.
- `deg_all_comparisons.csv.gz`: Additional file 13; the 15 comparison sheets combined into one table
  with a `comparison` column, Trinotate's `.` placeholders blanked, and the file gzip-compressed.
- `gene_annotation_trinotate_trimmed.csv.gz`: Additional file 7. The original Trinotate export has
  16 columns at 120 MB; the dashboard only reads the gene ID and the parsed BLASTX best-hit
  description, so it was trimmed to those two columns, collapsed to one row per gene (preferring an
  annotated isoform when one exists) and gzip-compressed to under 1 MB, with identical values for
  the columns used.

## About the data

- **Generation.** Reads from 15 high-quality samples (2 to 3 replicates per stage; 3 outlier
  replicates were already excluded by the original authors) were mapped to the study's de novo
  reference transcriptome.
- **Normalization.** Counts were TMM-normalized (trimmed mean of M-values). TMM rescales each
  sample's library so a handful of very highly expressed transcripts cannot skew the comparison
  between samples; it corrects for differences in sequencing depth and RNA composition, so a stage
  with more total reads does not just look like it has "more of everything."
- **Interpretation.** Each bar is the mean of that stage's replicates, showing relative transcript
  abundance during regeneration. The exported CSV files include both the stage means and every
  replicate.
- **Differential-expression status.** For curated marker genes, the paper's own precomputed calls
  are used; for every other gene, the status comes from the DEG results table.

### Data cleaning rules applied

1. Gene IDs and sample columns are standardized to strings. Outlier replicates are already excluded
   upstream.
2. Trinotate's `.` missing-value placeholder is converted to a real missing value, and
   transcript-level annotation is collapsed to one row per gene (preferring an annotated isoform).
3. The curated marker list's 3-row header and its `"NA"` stage label (which would otherwise be read
   as a missing value) are parsed explicitly by column position.

## Reference transcriptome

The BLAST search uses the study's own assembled reference transcriptome (ENA TSA
[HBZZ01](https://www.ebi.ac.uk/ena/browser/view/HBZZ01)), which produced this dataset's
`PladumEVm...` gene IDs, from Paré et al. (2023) cited above.

## BLAST search settings

- **Database:** `pare2023_blast_db.zip` from the repository's [BLAST databases release](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1)
  (`blast_db/pare_transcriptome`). It was built from HBZZ01 after rewriting each FASTA header so the
  `PladumEVm...` transcript ID comes first, with `makeblastdb -dbtype nucl -parse_seqids`. The exact
  commands are in the comment at the top of the notebook's BLAST setup cell.
- **Search settings:** searches use **dc-megablast** (made for cross-species and moderately divergent
  sequences) and only report hits with an **E-value of 1e-5 or lower**, so every hit shown is a
  statistically significant match. Both are set by `BLAST_TASK` and `BLAST_EVALUE_CUTOFF` in the
  notebook's **⚙️ Settings** cell if you want a stricter or looser search.

# PlatyHeads Expression Dashboard

> Schenk, S., Bannister, S. C., Sedlazeck, F. J., Anrather, D., Minh, B. Q., Bileck, A., Hartl, M., von Haeseler, A., Gerner, C., Raible, F., & Tessmar-Raible, K. (2019). Combined transcriptome and proteome profiling reveals specific molecular brain signatures for sex, maturation and circalunar clock phase. *eLife, 8*, e41556. https://doi.org/10.7554/eLife.41556

**Dashboard authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).
**Lab:** Özpolat Lab, Washington University in St. Louis. **Year:** 2026

Installation, quick start and how to cite the dashboards are in the [main README](../README.md).

## What this dashboard shows

Transcript expression in *Platynereis dumerilii* heads across the paper's maturation cohorts
(immature, premature and mature, split by sex), as bar charts, a hierarchically clustered heatmap,
and InterPro annotation lookups. Preset pairwise comparisons (such as Immature vs Mature) are
available alongside free stage selection.

## What's in this folder

| File | What it is |
|---|---|
| `PlatyHeads_Expression_Dashboard.ipynb` | The dashboard notebook. |
| `_count_elife-41556-fig3-data13-v2.xlsx` | Data 13 (maturation counts): the master expression matrix from the paper's supplementary files. |
| `InterproAnnotation_trimmed.csv.gz` | InterPro functional annotation, trimmed to the 4 columns the dashboard uses (see below). |

**Data source, license and changes.** Both data files come from the supplementary source data of
Schenk et al. 2019, published under the
[Creative Commons Attribution 4.0 license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
the originals are available at <https://doi.org/10.7554/eLife.41556> (Figure 3 source data 13 and
Figure 2 source data 3). Data 13 is included as published. The original InterPro export has 15
columns across 963,558 rows (about 180 MB); the dashboard only reads 4 of them, so it was trimmed to
those columns and gzip-compressed to about 6 MB, with identical values for the columns used. The
full export (for GO-term or pathway analysis outside the dashboard) is Figure 2 source data 3.

## About the data

- **Source matrix.** The dashboard uses Data 13 (maturation counts), the study's comprehensive
  master matrix, which covers the complete developmental timeline and includes the sex-specific
  sub-datasets found in other files.
- **Generation.** The values are normalized transcript abundances (not raw read counts), generated
  by mapping RNA-seq reads back to the study's de novo reference assembly.
- **Normalization.** Normalization was performed upstream by the original study; the dashboard reads
  Data 13 exactly as published. See the Methods of Schenk et al. (2019) for the procedure.
- **Interpretation.** Values show the relative activity of each gene across the head-tissue
  profiles, allowing direct comparisons between cohorts.

### Data cleaning rules applied

Before any transcript reaches the plots or filters:

1. **Contamination removal:** any sequence flagged with `_contamination` is removed from the matrix.
2. **Transcript IDs only:** the matrix keeps only identifiers beginning with `comp...`;
   non-standard rows (for example `dax`, `gene17`) are filtered out.

## Reference transcriptome

The BLAST search uses the study's own **HALR01** head transcriptome assembly (ENA TSA
[HALR01](https://www.ebi.ac.uk/ena/browser/view/HALR01)), which contains every gene ID in Data 13,
from Schenk et al. (2019) cited above.

## BLAST search settings

- **Database:** `schenk2019_blast_db.zip` from the repository's [BLAST databases release](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1)
  (`blast_db/schenk_transcriptome`). It was built from HALR01 after rewriting each FASTA header so
  the `comp..._c#_seq#` ID comes first, with `makeblastdb -dbtype nucl -parse_seqids`. The exact
  commands are in the comment at the top of the notebook's BLAST setup cell.
- **Search settings:** searches use **dc-megablast** (made for cross-species and moderately divergent
  sequences) and only report hits with an **E-value of 1e-5 or lower**, so every hit shown is a
  statistically significant match. Both are set by `BLAST_TASK` and `BLAST_EVALUE_CUTOFF` in the
  notebook's **⚙️ Settings** cell if you want a stricter or looser search.

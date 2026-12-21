# Andreatta Fold-Change Comparison Dashboard

> Andreatta, G., Scaramuzza, F., Ćorić, A., Orel, L., Mat, A. M., Takekata, H., Poehn, B., Milivojev, N., & Tessmar-Raible, K. (2026). Photoreceptor control of *Platynereis* growth and lifespan via evolutionarily conserved molecular pathways. *PNAS, 123*(12), e2514719123. https://doi.org/10.1073/pnas.2514719123

**Dashboard authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).
**Lab:** Özpolat Lab, Washington University in St. Louis. **Year:** 2026

Installation, quick start and how to cite the dashboards are in the [main README](../README.md).

## What this dashboard shows

Log2 fold-change results from ~20 pairwise differential-expression (DE) comparisons between
*Platynereis dumerilii* genotypes (l-cry⁻ᐟ⁻, nr0b1/2⁻ᐟ⁻, nr0b1/2⁺ᐟ⁻, and their respective wild
types). Unlike the other dashboards, there is no single expression matrix: the dashboard shows the
**log2 fold change of each gene across whichever pairwise comparisons it was tested in**, as
significance-colored bar charts, a hierarchically clustered log2FC heatmap, and annotation lookups.

## What's in this folder

| File | What it is |
|---|---|
| `Fold_Change_Comparison_Dashboard.ipynb` | The dashboard notebook. |
| `pnas.2514719123.sd01.xlsx` | PNAS Dataset S1: l-cry DE results, immature and premature female heads (4 sheets). |
| `pnas.2514719123.sd03.xlsx` | PNAS Dataset S3: l-cry and nr0b1/2 DE results, immature heads, two independent analyses (8 sheets). |
| `pnas.2514719123.sd04.xlsx` | PNAS Dataset S4: nr0b1/2 and l-cry DE results, immature worms (8 sheets). |
| `pnas.2514719123.sd05.xlsx` | PNAS Dataset S5: the authors' curated genes of interest with clean gene symbols, used for symbol-based search. |

**Data files and license.** The four `.xlsx` files are the paper's supplementary Datasets S1, S3, S4
and S5, included exactly as published and unmodified. They are © the authors and distributed under
the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 license (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/),
which does not permit sharing modified versions; the originals are available from the paper's
Supporting Information at <https://doi.org/10.1073/pnas.2514719123>. This repository therefore does
not include any combined or cleaned copy of the data. Instead, when the notebook runs, it reads the
20 DE sheets and the 4 curated sheets and combines and cleans them in memory (about 20 to 30
seconds).

## About the data

- **Gene IDs.** Each comparison was mapped onto either the draft **genome** (`XLOC_...` gene IDs,
  from the pdumv021 annotation of Mutemi et al. 2025) or a **reference transcriptome**
  (`comp..._c#_seq#` IDs, from the HALR01 head transcriptome of Schenk et al. 2019). 99.9% of the
  `XLOC_...` IDs are in pdumv021 (the rest are mitochondrial genes such as `gene-COX2`), and 99.8% of
  the `comp...` IDs are in HALR01 (the rest are entries flagged `_contamination`).
- **Normalization.** This dashboard does not show absolute expression, so no normalization is
  performed here. Every log2FC and padj value is read directly from the paper's precomputed DE
  tables, generated with the authors' own normalization and DE-testing pipeline (see the paper's
  Methods).
- **Significance.** Bars are colored red (significant up), blue (significant down) or gray (not
  significant, padj ≥ 0.05). Bars above zero mean higher in the mutant.
- **Why many comparisons show "Not tested".** Genome-mapped (`XLOC_...`) and transcriptome-mapped
  (`comp...`) genes are two separate ID spaces, so a genome gene never has data in a
  transcriptome-mapped sheet and vice versa. Dataset S1 also covers only a curated subset of genes
  for specific figure panels, while S3 and S4 are much larger. Untested comparisons are left out of
  the bar charts and shown as `-` in the status table.

### Data quirks handled when the files are loaded

- Dataset S3A, as published, repeats the same 2,319-row gene list about 30 times, so its ~66,745
  exact-duplicate rows are removed.
- Annotation strings were parsed into a clean best-hit description from the compound BLAST format.
- Dataset S5's curated gene-of-interest list (with clean, human-readable gene symbols like
  `cp17a1/2`, `dhr11`) is used as a symbol-search shortcut.

## Reference transcriptomes

The BLAST search covers both kinds of gene IDs in this dataset, using two references:

- **pdumv021** transcripts, for the genome-mapped `XLOC_...` genes. Each transcript's FASTA header
  carries its `XLOC_...` gene ID, so a hit maps directly onto a gene in the dashboard.
  Mutemi, K. N., Simakov, O., Pan, L., Santangeli, L., Null, R. W., et al. (2025). A genome resource for the marine annelid *Platynereis* spp. *BMC Genomics, 26*, 665. https://doi.org/10.1186/s12864-025-11727-2
- **HALR01** head transcriptome (ENA TSA [HALR01](https://www.ebi.ac.uk/ena/browser/view/HALR01)),
  for the transcriptome-mapped `comp..._c#_seq#` genes.
  Schenk, S., Bannister, S. C., Sedlazeck, F. J., Anrather, D., Minh, B. Q., Bileck, A., Hartl, M., von Haeseler, A., Gerner, C., Raible, F., & Tessmar-Raible, K. (2019). Combined transcriptome and proteome profiling reveals specific molecular brain signatures for sex, maturation and circalunar clock phase. *eLife, 8*, e41556. https://doi.org/10.7554/eLife.41556

## BLAST search settings

- **Database:** `andreatta2026_blast_db.zip` from the repository's [BLAST databases release](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1),
  containing both references (`blast_db/andreatta_transcriptome` for HALR01 and
  `blast_db/andreatta_pdumv021` for pdumv021). Every search runs against both; the **Reference**
  column in the results shows which one each hit came from.
- **Search settings:** searches use **dc-megablast** (made for cross-species and moderately divergent
  sequences) and only report hits with an **E-value of 1e-5 or lower**, so every hit shown is a
  statistically significant match. Both are set by `BLAST_TASK` and `BLAST_EVALUE_CUTOFF` in the
  notebook's **⚙️ Settings** cell if you want a stricter or looser search.
- **Building the databases yourself:** HALR01 headers are rewritten so the `comp..._c#_seq#` ID comes
  first, then each FASTA is built with `makeblastdb -dbtype nucl -parse_seqids`. The exact commands
  are in the comment at the top of the notebook's BLAST setup cell.

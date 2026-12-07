# Annelid Transcriptome Expression Dashboards

Five self-contained Jupyter dashboards for interactively exploring published annelid transcriptome
datasets: pick genes by ID, paste a list, or search by annotation keyword, then generate bar charts,
hierarchically-clustered heatmaps, and annotation lookups, all exportable as publication-ready vector
PDFs and CSVs.

**Authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).

**Lab:** Özpolat Lab, Washington University in St. Louis.

**Year:** 2026

## Dashboards

| Folder | Study | What it explores |
|---|---|---|
| [`Schenk2019_PlatyHeads_Dashboard/`](Schenk2019_PlatyHeads_Dashboard/) | Schenk et al. 2019, *eLife* | Head-maturation transcriptome (Immature/Premature/Mature, by sex) |
| [`Vianello2026_GutExpression_Dashboard/`](Vianello2026_GutExpression_Dashboard/) | Vianello et al. 2026 | Gut expression along 10 anterior-to-posterior segments |
| [`Pare2023_Regeneration_Dashboard/`](Pare2023_Regeneration_Dashboard/) | Paré et al. 2023, *BMC Genomics* | Posterior regeneration across 6 stages (0–5dpa + control) |
| [`Andreatta2026_FoldChange_Dashboard/`](Andreatta2026_FoldChange_Dashboard/) | Andreatta et al. 2026, *PNAS* | log2 fold-change across ~20 genotype-comparison DE analyses |
| [`Ribeiro2019_Regeneration_Dashboard/`](Ribeiro2019_Regeneration_Dashboard/) | Ribeiro et al. 2019, *BMC Genomics* | Whole-body regeneration in two syllid species |

## How to cite

If you use these dashboards in your work, please cite:

> Ribeiro, R. P., Hong, K., Krawczynski, A., Stemmler, F., & Özpolat, B. D. (2026). Repeated
> regeneration prolongs the juvenile stage and extends lifespan in the annelid *Platynereis
> dumerilii*. *bioRxiv*. https://doi.org/10.64898/2026.11.16.767108

This is a preprint and has not yet been peer reviewed; this citation will be updated when the
article is published. Please also cite the original study for each dataset you use (listed under
**Data sources** below).

## Data sources

All datasets were produced by the original authors and are publicly available.
This repository includes processed data files from these studies, redistributed
with attribution under their original licenses. If you use these dashboards,
please also cite the original studies:

- Schenk, S., Bannister, S. C., Sedlazeck, F. J., Anrather, D., Minh, B. Q., Bileck, A., Hartl, M., von Haeseler, A., Gerner, C., Raible, F., & Tessmar-Raible, K. (2019). Combined transcriptome and proteome profiling reveals specific molecular brain signatures for sex, maturation and circalunar clock phase. *eLife, 8*, e41556. https://doi.org/10.7554/eLife.41556 · Data: [https://elifesciences.org/articles/41556#data]
- Vianello, S. D., Lin, C.-Y., Pinem, W. C., Li, H.-R., Li, K.-L., et al. (2026). Comparative transcriptomics reveal the common anteroposterior molecular blueprint of adult bilaterian guts. *PLOS Biology, 24*(1), e3003571. https://doi.org/10.1371/journal.pbio.3003571 · Data: [https://doi.org/10.5281/zenodo.17746910]
- Paré, L., Bideau, L., Baduel, L., Dalle, C., Benchouaia, M., Schneider, S. Q., Laplane, L., Clément, Y., Vervoort, M., & Gazave, E. (2023). Transcriptomic landscape of posterior regeneration in the annelid *Platynereis dumerilii*. *BMC Genomics, 24*, 583. https://doi.org/10.1186/s12864-023-09602-z · Data: supplementary information, [https://link.springer.com/article/10.1186/s12864-023-09602-z#MOESM2]
- Andreatta, G., Scaramuzza, F., Ćorić, A., Orel, L., Mat, A. M., Takekata, H., Poehn, B., Milivojev, N., & Tessmar-Raible, K. (2026). Photoreceptor control of *Platynereis* growth and lifespan via evolutionarily conserved molecular pathways. *PNAS, 123*(12), e2514719123. https://doi.org/10.1073/pnas.2514719123 · Data: supplementary information, [https://www.pnas.org/doi/10.1073/pnas.2514719123#supplementary-materials]
- Ribeiro, R. P., Ponz-Segrelles, G., Bleidorn, C., & Aguado, M. T. (2019). Comparative transcriptomics in Syllidae (Annelida) indicates that posterior regeneration and regular growth are comparable, while anterior regeneration is a distinct process. *BMC Genomics, 20*, 855. https://doi.org/10.1186/s12864-019-6223-y · Data: [https://github.com/rannypribeiro/Regeneration_transcriptomics], SRA BioProjects PRJNA517681 and PRJNA517687

Code in this repository is released under the MIT License (see `LICENSE`).
Data files remain the property of their original authors and are subject to the
licenses of their original sources. Andreatta et al. (2026) data are redistributed unmodified under CC BY-NC-ND 4.0.
Vianello et al. (2026) data are redistributed unmodified under GPL-3.0 (license text included in that folder).

Each folder is fully standalone with its own notebook, data files, and a detailed README with
step-by-step setup and citation details. **Open the README inside the dashboard folder you want**
for the complete walkthrough.

## Quick start

If you've never used Python or Jupyter before, follow the full "Getting started" section in the
dashboard folder's own README, it walks through everything from installing Python. In short:

1. **Install Python** — the [Miniconda installer](https://www.anaconda.com/download/success)
   (pick your OS, accept the defaults).
2. **Download this project** — green **`<> Code`** button → **Download ZIP**, then unzip it.
3. **Open a terminal** (Anaconda Prompt on Windows; Terminal on macOS/Linux) and `cd` into the
   dashboard folder you want.
4. **Start Jupyter:**
   ```bash
   pip install notebook
   jupyter notebook
   ```
   then click the `.ipynb` file.
5. **Run the notebook.** The first code cell is a **dependency check** that automatically installs
   any missing Python packages: run it first, then do **Kernel → Restart Kernel and Run All
   Cells**. The interactive dashboard appears at the bottom.

### Installing the packages manually (optional)

The dependency-check cell does this for you, but if you'd rather install by hand:

```bash
pip install pandas numpy matplotlib seaborn scipy ipywidgets openpyxl pyreadr
```

(`openpyxl` is only needed by the Schenk and Vianello dashboards; `pyreadr` only by Vianello.)

## BLAST sequence search (optional, per dashboard)

Every dashboard includes an optional cell for looking up a pasted nucleotide sequence against that
study's reference transcriptome. **This is entirely optional;** the rest of each dashboard works
without it. It needs two things: the free [NCBI BLAST+](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
programs, and a search database for that study.

### Option 1: set it up automatically (easiest)

At the top of each notebook's first code cell, change

```python
SET_UP_BLAST = False
```

to `SET_UP_BLAST = True`, then run the notebook. It installs BLAST+ into a `blast_bin/` folder
and downloads that dashboard's ready-made database into a `blast_db/` folder, next to the notebook.
Each step is skipped once it is done, so the download only happens the first time. Leaving it
`False` skips BLAST; the BLAST section of the notebook then offers one-click install and download
buttons instead.

### Option 2: download the database yourself

The ready-made databases are attached to this repository's
[**BLAST databases release**](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1):

| Dashboard | File | Size |
|---|---|---|
| Andreatta 2026 | `andreatta2026_blast_db.zip` | ~65 MB |
| Paré 2023 | `pare2023_blast_db.zip` | ~150 MB |
| Ribeiro 2019 (both species) | `ribeiro2019_blast_db.zip` | ~260 MB |
| Schenk 2019 | `schenk2019_blast_db.zip` | ~65 MB |

Download the zip for your dashboard and unzip it **inside that dashboard's folder**, so that a
`blast_db/` folder sits next to the notebook (if your unzip tool adds an extra folder around it,
move `blast_db/` up one level). BLAST+ itself can be installed from the notebook's install button,
from the [NCBI installers](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/), or with
`conda install -c bioconda blast`.

The Vianello dashboard has no ready-made database, because its reference transcriptome (pdumv021)
is not publicly distributed; its README explains how to build one if you have the file.

Searches use **dc-megablast** (suited to cross-species and moderately divergent sequences) and
only report hits with an **E-value of 1e-5 or lower**. Both can be changed at the top of each
notebook's BLAST setup cell. Full per-study details are in each dashboard's README.

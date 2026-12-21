# Annelid Transcriptome Expression Dashboards

**Authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).

**Lab:** Özpolat Lab, Washington University in St. Louis.

**Year:** 2026

Five self-contained, interactive Jupyter dashboards designed to facilitate the exploration and
visualization of gene expression data from published differential gene expression studies in
annelids. Users can select individual genes by their dataset-specific identifiers, paste a list of
identifiers, or search for genes of interest using gene names or annotation keywords, when
available.

Because some datasets are derived from de novo transcriptome assemblies, gene identifiers are
assembly-specific and may correspond to transcripts or contigs rather than standardized gene names.
Furthermore, genes of interest may be missing from the assembly or lack functional annotation,
limiting their identification through keyword searches. Therefore, the absence of a search result
does not necessarily indicate the absence of the gene or its expression. To overcome some of these
limitations, an optional BLAST search is integrated into the dashboards, allowing users to identify
candidate genes or transcripts based on sequence similarity, independently of existing annotations.

The dashboards allow users to explore gene expression patterns across experimental conditions,
generate customizable bar charts and hierarchically clustered heatmaps, and retrieve available
functional annotations. Visualizations and associated data can be exported as editable PDFs and CSV
files, respectively.

## Dashboards

| Folder | Study | What it explores |
|---|---|---|
| [`Andreatta2026_FoldChange_Dashboard/`](Andreatta2026_FoldChange_Dashboard/) | Andreatta et al. 2026, *PNAS* | log2 fold change across ~20 genotype-comparison DE analyses |
| [`Pare2023_Regeneration_Dashboard/`](Pare2023_Regeneration_Dashboard/) | Paré et al. 2023, *BMC Genomics* | Posterior regeneration across 6 stages (0–5 dpa + control) |
| [`Ribeiro2019_Regeneration_Dashboard/`](Ribeiro2019_Regeneration_Dashboard/) | Ribeiro et al. 2019, *BMC Genomics* | Whole-body regeneration in two syllid species |
| [`Schenk2019_PlatyHeads_Dashboard/`](Schenk2019_PlatyHeads_Dashboard/) | Schenk et al. 2019, *eLife* | Head maturation (immature / premature / mature, by sex) |
| [`Vianello2026_GutExpression_Dashboard/`](Vianello2026_GutExpression_Dashboard/) | Vianello et al. 2026, *PLOS Biology* | Gut expression along 10 anterior-to-posterior segments |

Each folder is standalone: its notebook, its data files, and a README with the details specific to
that study (data files, processing, reference transcriptomes and BLAST settings).

## How to cite

If you use these dashboards in your work, please cite:

> Ribeiro, R. P., Hong, K., Krawczynski, A., Stemmler, F., & Özpolat, B. D. (2026). Repeated
> regeneration prolongs the juvenile stage and extends lifespan in the annelid *Platynereis
> dumerilii*. *bioRxiv*. https://doi.org/10.64898/2026.11.16.767108

This is a preprint and has not yet been peer reviewed; this citation will be updated when the
article is published. Please also cite the original study for each dataset you use (listed under
**Data sources** at the end of this page).

## Before you start: install what you need

You only need to do this once per computer.

### 1. Install Python

- **Windows:** download the latest Python installer from
  <https://www.python.org/downloads/windows/> ("Windows installer (64-bit)"). On the first screen
  of the installer, tick **Add python.exe to PATH**, then click **Install Now**.
- **macOS:** download the latest Python installer from <https://www.python.org/downloads/macos/>
  ("macOS 64-bit universal2 installer") and run it. When it finishes, open the **Python** folder in
  **Applications** and double-click **Install Certificates.command** (this lets Python download
  files, such as the optional BLAST databases).

If you already use Anaconda or Miniconda, you can skip this step and type the commands below in
**Anaconda Prompt** (Windows) or **Terminal** (macOS) instead.

### 2. Install JupyterLab (or Jupyter Notebook) and the packages the dashboards use

The dashboards run in **JupyterLab** or the classic **Jupyter Notebook**; the command below installs
both, so you can use either. More about them: <https://jupyter.org/install>.

- **Windows:** open **Command Prompt** (Start menu → type `cmd` → Enter) and run:

  ```
  python -m pip install jupyterlab notebook pandas numpy matplotlib seaborn scipy ipywidgets openpyxl pyreadr
  ```

- **macOS:** open **Terminal** (Applications → Utilities → Terminal) and run:

  ```bash
  python3 -m pip install jupyterlab notebook pandas numpy matplotlib seaborn scipy ipywidgets openpyxl pyreadr
  ```

Each notebook also checks for these packages when it runs and installs any that are missing.

### 3. Download the dashboards

On this repository's GitHub page, click the green **`<> Code`** button → **Download ZIP**, then
unzip it somewhere easy to find (for example your Desktop or Documents folder). The unzipped folder
is called `annelid-expression-dashboards-main`. If you use `git`, you can instead run
`git clone https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards.git`.

## Quick start

### Windows

1. Open **Command Prompt** and move into the dashboards folder. Type `cd ` (with a space), drag the
   `annelid-expression-dashboards-main` folder onto the window to fill in its path, and press Enter.
   For example:

   ```
   cd "C:\Users\YourName\Desktop\annelid-expression-dashboards-main"
   ```

2. Start Jupyter:

   ```
   python -m jupyterlab
   ```

   (or `python -m notebook` for the classic Jupyter Notebook interface).
3. The Jupyter interface opens in your default web browser. If it does not, copy the link starting
   with `http://localhost:8888` from the Command Prompt window into your browser.
4. In the file browser on the left, double-click the folder of the dataset you want to explore
   (for example `Pare2023_Regeneration_Dashboard`).
5. Double-click the notebook file inside it (the file ending in `.ipynb`).
6. *(Optional)* To use BLAST, change `SET_UP_BLAST = False` to `SET_UP_BLAST = True` in the
   **⚙️ Settings** cell near the top.
7. Run the notebook: click **Kernel → Restart Kernel**, then **Run → Run All Cells**. The first run
   takes a little longer. The BLAST search (**Module 1**) and the interactive dashboard
   (**Module 2**) appear further down the page.
8. Keep the Command Prompt window open while you work. To stop, close the browser tab and press
   **Ctrl+C** in the Command Prompt window.

### macOS

1. Open **Terminal** and move into the dashboards folder. Type `cd ` (with a space), drag the
   `annelid-expression-dashboards-main` folder onto the window to fill in its path, and press
   Return. For example:

   ```bash
   cd ~/Desktop/annelid-expression-dashboards-main
   ```

2. Start Jupyter:

   ```bash
   python3 -m jupyterlab
   ```

   (or `python3 -m notebook` for the classic Jupyter Notebook interface).
3. The Jupyter interface opens in your default web browser. If it does not, copy the link starting
   with `http://localhost:8888` from the Terminal window into your browser.
4. In the file browser on the left, double-click the folder of the dataset you want to explore.
5. Double-click the notebook file inside it (the file ending in `.ipynb`).
6. *(Optional)* To use BLAST, change `SET_UP_BLAST = False` to `SET_UP_BLAST = True` in the
   **⚙️ Settings** cell near the top.
7. Run the notebook: click **Kernel → Restart Kernel**, then **Run → Run All Cells**. The BLAST
   search (**Module 1**) and the interactive dashboard (**Module 2**) appear further down the page.
8. Keep the Terminal window open while you work. To stop, close the browser tab and press
   **Control+C** in Terminal.

### Using a dashboard

- **Module 2: Gene Expression Exploration** is the main dashboard: choose the conditions, choose
  genes (filter list, paste box, or keyword search), then click **🎯 Generate Visuals**.
- **💾 Export Active Results** saves the bar charts and heatmap as editable vector PDFs, plus CSV
  tables of the expression values behind them, into a new dated folder. If a heatmap looks wrong in
  your PDF viewer, choose an image resolution under **Heatmap PDF** before exporting.
- The code cells are collapsed on purpose: you only need the **⚙️ Settings** cell and the controls
  the notebook displays.

## BLAST sequence search (optional)

Each dashboard includes an optional BLAST search (**Module 1**) for finding which genes in that
dataset match a nucleotide sequence you paste in. The rest of each dashboard works without it. It
needs the free [NCBI BLAST+](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
programs and a search database for that study.

### Option 1: set it up automatically (easiest)

In the notebook's **⚙️ Settings** cell, change

```python
SET_UP_BLAST = False
```

to `SET_UP_BLAST = True`, then run the notebook. It installs BLAST+ into a `blast_bin/` folder and
downloads that dashboard's ready-made database into a `blast_db/` folder, next to the notebook.
Each step is skipped once it is done, so the download only happens the first time. With
`SET_UP_BLAST = False`, the BLAST section offers one-click install and download buttons instead.

### Option 2: download the database yourself

The ready-made databases are attached to this repository's
[**BLAST databases release**](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1):

| Dashboard | File | Reference(s) | Size |
|---|---|---|---|
| Andreatta 2026 | `andreatta2026_blast_db.zip` | HALR01 and pdumv021 | ~150 MB |
| Paré 2023 | `pare2023_blast_db.zip` | HBZZ01 | ~150 MB |
| Ribeiro 2019 | `ribeiro2019_blast_db.zip` | both species' Trinity assemblies | ~260 MB |
| Schenk 2019 | `schenk2019_blast_db.zip` | HALR01 | ~65 MB |
| Vianello 2026 | `vianello2026_blast_db.zip` | pdumv021 | ~85 MB |

Download the zip for your dashboard and unzip it **inside that dashboard's folder**, so that a
`blast_db/` folder sits next to the notebook (if your unzip tool adds an extra folder around it,
move `blast_db/` up one level). BLAST+ itself can be installed with the notebook's install button,
from the [NCBI installers](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/), or with
`conda install -c bioconda blast`.

By default, searches use **dc-megablast** (suited to cross-species and moderately divergent
sequences) and only report hits with an **E-value of 1e-5 or lower**. Both can be changed in each
notebook's **⚙️ Settings** cell. Each dashboard's README describes its reference transcriptome(s).

## License

Code in this repository is released under the MIT License (see `LICENSE`). Data files remain the
property of their original authors and are subject to the licenses of their original sources.
Andreatta et al. (2026) data are redistributed unmodified under CC BY-NC-ND 4.0. Vianello et al.
(2026) data are redistributed unmodified under GPL-3.0 (license text included in that folder).

## Data sources

All datasets were produced by the original authors and are publicly available. This repository
includes processed data files from these studies, redistributed with attribution under their
original licenses. If you use these dashboards, please also cite the original studies.

### RNA-seq datasets

- Andreatta, G., Scaramuzza, F., Ćorić, A., Orel, L., Mat, A. M., Takekata, H., Poehn, B., Milivojev, N., & Tessmar-Raible, K. (2026). Photoreceptor control of *Platynereis* growth and lifespan via evolutionarily conserved molecular pathways. *PNAS, 123*(12), e2514719123. https://doi.org/10.1073/pnas.2514719123 · Data: supplementary information, [https://www.pnas.org/doi/10.1073/pnas.2514719123#supplementary-materials]
- Paré, L., Bideau, L., Baduel, L., Dalle, C., Benchouaia, M., Schneider, S. Q., Laplane, L., Clément, Y., Vervoort, M., & Gazave, E. (2023). Transcriptomic landscape of posterior regeneration in the annelid *Platynereis dumerilii*. *BMC Genomics, 24*, 583. https://doi.org/10.1186/s12864-023-09602-z · Data: supplementary information, [https://link.springer.com/article/10.1186/s12864-023-09602-z#MOESM2]
- Ribeiro, R. P., Ponz-Segrelles, G., Bleidorn, C., & Aguado, M. T. (2019). Comparative transcriptomics in Syllidae (Annelida) indicates that posterior regeneration and regular growth are comparable, while anterior regeneration is a distinct process. *BMC Genomics, 20*, 855. https://doi.org/10.1186/s12864-019-6223-y · Data: [https://github.com/rannypribeiro/Regeneration_transcriptomics], SRA BioProjects PRJNA517681 and PRJNA517687
- Schenk, S., Bannister, S. C., Sedlazeck, F. J., Anrather, D., Minh, B. Q., Bileck, A., Hartl, M., von Haeseler, A., Gerner, C., Raible, F., & Tessmar-Raible, K. (2019). Combined transcriptome and proteome profiling reveals specific molecular brain signatures for sex, maturation and circalunar clock phase. *eLife, 8*, e41556. https://doi.org/10.7554/eLife.41556 · Data: [https://elifesciences.org/articles/41556#data]
- Vianello, S. D., Lin, C.-Y., Pinem, W. C., Li, H.-R., Li, K.-L., et al. (2026). Comparative transcriptomics reveal the common anteroposterior molecular blueprint of adult bilaterian guts. *PLOS Biology, 24*(1), e3003571. https://doi.org/10.1371/journal.pbio.3003571 · Data: [https://doi.org/10.5281/zenodo.17746910]

### Other transcriptome data sources

Reference transcriptomes used for the BLAST search databases:

- Mutemi, K. N., Simakov, O., Pan, L., Santangeli, L., Null, R. W., et al. (2025). A genome resource for the marine annelid *Platynereis* spp. *BMC Genomics, 26*, 665. https://doi.org/10.1186/s12864-025-11727-2 · pdumv021 transcripts (Andreatta and Vianello databases)
- Schenk, S., Bannister, S. C., Sedlazeck, F. J., Anrather, D., Minh, B. Q., Bileck, A., Hartl, M., von Haeseler, A., Gerner, C., Raible, F., & Tessmar-Raible, K. (2019). Combined transcriptome and proteome profiling reveals specific molecular brain signatures for sex, maturation and circalunar clock phase. *eLife, 8*, e41556. https://doi.org/10.7554/eLife.41556 · HALR01 head transcriptome, ENA TSA [https://www.ebi.ac.uk/ena/browser/view/HALR01] (Andreatta and Schenk databases)

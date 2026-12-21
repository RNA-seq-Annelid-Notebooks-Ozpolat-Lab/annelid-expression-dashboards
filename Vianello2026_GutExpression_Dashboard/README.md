# Vianello Gut Expression Dashboard

> Vianello, S. D., Lin, C.-Y., Pinem, W. C., Li, H.-R., Li, K.-L., et al. (2026). Comparative transcriptomics reveal the common anteroposterior molecular blueprint of adult bilaterian guts. *PLOS Biology, 24*(1), e3003571. https://doi.org/10.1371/journal.pbio.3003571 · Data: https://doi.org/10.5281/zenodo.17746910

**Dashboard authors:** Alina Krawczynski, Rannyele Passos Ribeiro (built with assistance from Claude).
**Lab:** Özpolat Lab, Washington University in St. Louis. **Year:** 2026

Installation, quick start and how to cite the dashboards are in the [main README](../README.md).

## What this dashboard shows

Transcript expression along the anterior-to-posterior axis of the *Platynereis dumerilii* gut, in
10 segments (mouth → stomodeum → transition1 → esophagus → transition2 → stomach → transition3 →
midgut → transition4 → hindgut), as bar charts, a hierarchically clustered heatmap, and annotation
lookups from a transcription-factor registry and a functional gene dictionary.

## What's in this folder

| File | What it is |
|---|---|
| `Gut_Expression_Dashboard.ipynb` | The dashboard notebook. |
| `VST_Pd_corrected.rds` | Master expression matrix: VST-normalized, batch-corrected values (37,392 transcripts x 30 samples). |
| `Pd_samplemetadata_standard.rds` | Maps each sample column to its gut segment and replicate number. |
| `Pd_dictionary_standard.rds` | Functional gene dictionary (symbol and description), keyed by `XLOC_...` gene ID. |
| `Pd_TF_ID.xlsx` | Curated transcription-factor registry, keyed by `XLOC_...` gene ID. |
| `LICENSE-GPL-3.0.txt` | The license the data files are distributed under. |

**Data files and license.** The four data files are copied unmodified from the authors' Zenodo
archive (`resources/` folder of `StefanoVianello/ASICOB_GCP_AdultBilaterianGuts` v1.1,
https://doi.org/10.5281/zenodo.17746910), which is distributed under the GNU General Public License
v3.0. They remain under that license, and a copy of it is included as `LICENSE-GPL-3.0.txt`.

## About the data

- **Generation.** Raw reads were mapped to the *Platynereis dumerilii* reference and counted per
  transcript (`counts_Pd.rds` in the authors' archive: 69,611 features x 30 samples).
- **Normalization.** Counts were variance-stabilizing transformed (VST) and batch-corrected across
  the 30 samples (10 gut segments x 3 replicates), giving 37,392 reliable transcripts. VST rescales
  each count so its variance no longer depends on its average expression level, keeping low- and
  high-abundance transcripts comparable; it is a standard step before clustering or visualization.
- **Interpretation.** Values are relative transcript abundance along the gut. Each bar is the mean of
  a segment's 3 replicates; the exported CSV files include both the means and every replicate.

### Data processing rules applied

1. **Index standardization:** all transcript identifiers are read as strings for consistent lookups.
2. **Replicate averaging:** each segment's 3 biological replicates (columns such as
   `Pd_mouth_1/2/3`) are averaged into one value per segment.
3. **Anatomical ordering:** segments are always shown in anterior-to-posterior order, taken from the
   source matrix's own column order.

## Reference transcriptome

The BLAST search uses the **pdumv021** transcripts, the genome annotation that produced this
dataset's `XLOC_...` gene IDs. Each transcript's FASTA header reads `TCONS_... XLOC_...`, so a hit
maps directly onto a gene in the dashboard.

> Mutemi, K. N., Simakov, O., Pan, L., Santangeli, L., Null, R. W., et al. (2025). A genome resource for the marine annelid *Platynereis* spp. *BMC Genomics, 26*, 665. https://doi.org/10.1186/s12864-025-11727-2

## BLAST search settings

- **Database:** `vianello2026_blast_db.zip` from the repository's [BLAST databases release](https://github.com/RNA-seq-Annelid-Notebooks-Ozpolat-Lab/annelid-expression-dashboards/releases/tag/blast-databases-v1)
  (`blast_db/vianello_transcriptome`), built directly from `pdumv021.transcripts.fasta` with
  `makeblastdb -dbtype nucl -parse_seqids` (no header rewriting needed).
- **Search settings:** searches use **dc-megablast** (made for cross-species and moderately divergent
  sequences) and only report hits with an **E-value of 1e-5 or lower**, so every hit shown is a
  statistically significant match. Both are set by `BLAST_TASK` and `BLAST_EVALUE_CUTOFF` in the
  notebook's **⚙️ Settings** cell if you want a stricter or looser search.

# HSL7702_PROJECT_HARI

**Computational Analysis of Tani Phylogeny: A Multi-Metric Evaluation of Lexical and Phonetic Distance**
A multi-method study of lexical similarity, cognacy, and phonetic distance across six Tani languages of Northeast India, using the Leipzig-Jakarta wordlist as the comparative basis.

---

## Overview

This project applies three independent computational methods — Normalized Levenshtein Distance (NLD), LexStat/SCA, and PanPhon weighted phonetic distance — to quantify lexical relatedness among six languages of the Tani branch of the Trans-Himalayan family: **Galo, Nyishi, Mising, Adi, Tagin,** and **Apatani**. Each method is implemented in a self-contained Jupyter notebook that reads the same source dataset, produces its own distance matrices and dendrogram, and writes all output figures to disk. A paired *Analysis* + *Cognacy* notebook structure is followed for LexStat and PanPhon, separating distance-based visualization from threshold-based cognate counting.

The project was developed for the course **Computational Linguistics/Natural Language Understanding(HSL7702)** and represents a reproducible, end-to-end computational linguistics pipeline that can be re-run in its entirety simply by executing the notebooks in order.

---

## Repository Structure

```
HSL7702_PROJECT_HARI/
│
├── data/
│   └── Leipzig-Jakarta_Tani_Cognates_Latest.xlsx   ← primary input (provided)
│
├── output/                                          ← auto-populated on first run
│   ├── Pair_Wise_Raw_Edit_Distance.xlsx
│   ├── nld_figures/
│   │   ├── nld_summary_statistics.svg
│   │   ├── nld_dendrogram_heatmap.svg
│   │   ├── nld_threshold_analysis.svg
│   │   ├── nld_category_analysis.svg
│   │   ├── nld_category_cognate_bars.svg
│   │   ├── nld_category_pair_heatmap.svg
│   │   └── nld_psi_vs_strict.svg
│   ├── cognacy_figures/
│   │   ├── summary_statistics.svg
│   │   ├── cognacy_threshold_analysis.svg
│   │   ├── category_cognate_bars.svg
│   │   └── category_pair_heatmap.svg
│   ├── PanPhon_Analysis/
│   │   └── Figure_1_Dendrogram_DistanceMatrix.svg
│   └── panphon_figures/
│       ├── tani_panphon_dendrogram.svg
│       ├── panphon_summary_statistics.svg
│       ├── panphon_threshold_analysis.svg
│       ├── panphon_category_analysis.svg
│       ├── panphon_category_pair_heatmap.svg
│       └── panphon_psi_vs_strict.svg
│
├── Levenshtein_Distance.ipynb
├── LexStat_Analysis.ipynb
├── LexStat_Cognacy.ipynb
├── PanPhon_Analysis.ipynb
├── PanPhon_Cognacy.ipynb
└── README.md
```

> The `output/` folder is empty in the repository. All subdirectories and files within it are generated automatically when the notebooks are executed.

---

## Dataset

**`Leipzig-Jakarta_Tani_Cognates_Latest.xlsx`**

The dataset is a structured comparative wordlist based on the Leipzig-Jakarta list — a 100-item core vocabulary list specifically designed for cross-linguistic comparison (Tadmor, 2009). It contains IPA transcriptions for each concept across the six Tani languages, along with a `Category` column that groups concepts into semantic categories (e.g., body parts, environment, grammatical items, descriptive items, animals, verbs), enabling category-stratified analysis. The sheet used for phonetic (PanPhon) analysis is titled `Spreadsheet Phonetic Character ` (note the trailing space, which is preserved in code).

---

## Notebooks

### 1. `Levenshtein_Distance.ipynb`

The entry-point notebook for the project. It computes raw and normalized pairwise edit distances between all 15 language pairs using NLTK's `edit_distance` function. The notebook proceeds as follows:

- Installs all dependencies and loads the dataset.
- Computes raw edit distance for each concept pair with substitution cost set to 2.
- Saves the raw distance table to `output/Pair_Wise_Raw_Edit_Distance.xlsx`.
- Computes normalized Levenshtein distance (NLD), dividing raw distance by the length of the longer string.
- Saves the NLD table to `data/Pair_Wise_Normalized_Edit_Distance.xlsx` for downstream use.
- Builds pairwise distance matrices, a similarity matrix, strict cognate counts, and Partial Similarity Index (PSI) scores.
- Generates a full suite of visualizations: pairwise similarity bars, a language centrality chart, a UPGMA dendrogram, a distance heatmap, cognate rate curves across multiple thresholds, NLD bin distribution tables, category-wise mean distance and PSI figures, and a PSI-vs-strict comparison bar chart.
- All figures are saved to `output/nld_figures/` in SVG format.

**Key parameters:**
| Parameter | Value |
|---|---|
| Cognate threshold (main) | 0.30 |
| Threshold sweep | 0.10 – 0.50 (steps of 0.05) |
| Clustering method | UPGMA (average linkage) |

---

### 2. `LexStat_Analysis.ipynb`

Applies LingPy's LexStat algorithm to build a sound-correspondence-aware distance matrix, then visualizes it.

- Parses and cleans IPA forms (handles slash-separated variants, removes noise characters).
- Constructs a LingPy-compatible data dictionary from the Excel sheet.
- Runs `LexStat.get_scorer(runs=1000)` to learn language-specific sound correspondence weights.
- Clusters with `method="lexstat"` at threshold 0.60, assigning cognate set IDs.
- Computes a pairwise SCA (Sound Correspondence Alignment) distance matrix and reorders it to match the project's canonical language order.
- Produces a UPGMA dendrogram and distance heatmap, saved as `output/tani_lexstat_sca.svg`.

**Key parameters:**
| Parameter | Value |
|---|---|
| LexStat clustering threshold | 0.60 |
| Scorer runs | 1000 |
| Distance method | SCA (aggregate) |

---

### 3. `LexStat_Cognacy.ipynb`

A deeper cognacy analysis built on the same LexStat pipeline, adding threshold sweeps, per-pair cognate counts, and category-stratified breakdowns.

- Repeats the LexStat pipeline from `LexStat_Analysis.ipynb` and additionally saves a clean copy of the data dictionary before LexStat modifies it internally (used for threshold re-clustering).
- Computes SCA distances, builds a similarity matrix, and reports language centrality.
- Runs a threshold sweep from 0.30 to 0.80 (six levels), re-training LexStat at `runs=100` per threshold.
- Counts per-pair cognacy at the main threshold (0.60) by checking whether two languages share a cluster ID for each concept.
- Breaks down cognate percentages by semantic category and generates a Category × Language Pair pivot table.
- Produces: summary statistics figure, cognate rate curve, per-pair bar chart, category cognate bars (stacked and percentage), and a category–pair heatmap.
- All figures saved to `output/cognacy_figures/`.

**Key parameters:**
| Parameter | Value |
|---|---|
| Main cognacy threshold | 0.60 |
| Threshold sweep | 0.30, 0.40, 0.50, 0.60, 0.70, 0.80 |
| Sweep scorer runs | 100 per threshold |

---

### 4. `PanPhon_Analysis.ipynb`

Implements a custom phonetic distance measure using PanPhon's 24-feature articulatory representation. This notebook introduces a linguistically motivated, tiered feature-weighting schema specifically calibrated for Tani phonology.

- Loads PanPhon's `FeatureTable` and defines a 24-dimensional weight vector across four tiers: syllabicity and vowel height (Tier 1, weight 2.5–3.0), place and manner distinctions critical for Tani (Tier 2, weight 2.0), secondary manner features and length (Tier 3, weight 1.5), and cheap alternations like voicing (Tier 4, weight 1.0). Three post-publication PanPhon features irrelevant to Tani (velaric, hitone, hireg) are assigned weight 0.0.
- Implements a tokenizer that handles Cyrillic lookalikes, tone diacritics, IPA digraphs (ts, dz, tʃ, dʒ, tɕ, dʑ, tɬ), and phonemic length (doubling → ː).
- Computes weighted Euclidean distance between segments and uses dynamic programming (Needleman-Wunsch-style) for word-level alignment with a gap cost of 0.6.
- Builds pairwise distance matrices, runs UPGMA clustering, and visualizes the result as a dendrogram + heatmap (Figure 1).
- Includes a sanity check panel that verifies known collision bugs (e.g., t vs ʨ previously returning 0.0 under naive PanPhon lookup) are resolved.
- Output saved to `output/PanPhon_Analysis/`.

**Key parameters:**
| Parameter | Value |
|---|---|
| Cognate threshold | 0.25 |
| Gap cost | 0.6 |
| Active features | 21 of 24 (3 set to 0.0) |
| Clustering method | UPGMA |

---

### 5. `PanPhon_Cognacy.ipynb`

A patched and extended version of the PanPhon pipeline with six critical bug fixes applied, followed by a full cognacy and category analysis.

- **Fix 1:** Maps ʨ → tɕ and ʥ → dʑ before PanPhon lookup (these characters are absent from PanPhon's internal table and previously returned `None`, triggering the 0.5 fallback penalty).
- **Fix 2:** Averages all feature vectors returned by PanPhon for multi-character segments (previously only the first vector was used, causing digraphs to be misrepresented).
- **Fix 3:** Corrects the segment-level normalizer to `2 × √(W·W)` to account for PanPhon's ternary `{−1, 0, +1}` feature range (the previous denominator used `√(W·W)`, halving the effective scale).
- **Fix 6 (most impactful):** Corrects the word-level normalizer `_MAX_PER_POS` from `max(_MAX_DIST, GAP_COST) = 16.58` to `max(1.0, GAP_COST) = 1.0`. The original value compressed all word distances into the range `[0, 0.037]`, causing the cognate rate to appear as 100% at every threshold.
- After patches, the pipeline produces distance values in the linguistically meaningful range `[0.00, ~0.70]` for the Tani languages.
- Runs the same suite of analyses as `Levenshtein_Distance.ipynb`: summary statistics, threshold sweep (0.10–0.50), per-pair cognate counts, category-wise mean distance, PSI by category, category × pair heatmap, and PSI vs. strict cognate comparison.
- All figures saved to `output/panphon_figures/`.

**Key parameters:**
| Parameter | Value |
|---|---|
| Cognate threshold (main) | 0.30 |
| Threshold sweep | 0.10 – 0.50 (steps of 0.05) |
| Gap cost | 0.6 |
| `_MAX_PER_POS` (corrected) | 1.0 |

---

## Methods at a Glance

| Method | Notebook(s) | Distance Basis | Cognate Criterion |
|---|---|---|---|
| Normalized Levenshtein | `Levenshtein_Distance` | Character-level edit distance | NLD ≤ 0.30 |
| LexStat / SCA | `LexStat_Analysis`, `LexStat_Cognacy` | Sound-correspondence alignment | Shared cluster ID at threshold 0.60 |
| PanPhon Weighted | `PanPhon_Analysis`, `PanPhon_Cognacy` | Weighted articulatory feature distance | Distance ≤ 0.25 / 0.30 |

All three methods produce UPGMA-based phylogenetic trees over the six Tani languages, allowing for cross-method comparison of the inferred groupings.

---

## Requirements

All dependencies are installed automatically by each notebook at runtime. The full list is:

```
nltk
openpyxl
pandas
numpy
matplotlib
scipy
lingpy
python-levenshtein
panphon
```

Python 3.8 or later is recommended. A standard Jupyter environment (JupyterLab or Jupyter Notebook) is required to run the notebooks interactively.

---

## How to Run

1. Clone or download this repository so that the folder structure above is intact.
2. Ensure the input file `data/Leipzig-Jakarta_Tani_Cognates_Latest.xlsx` is present (it is not auto-generated).
3. Open a terminal in the project root and launch Jupyter:
   ```bash
   jupyter lab
   ```
4. Run the notebooks in the following order:
   ```
   Levenshtein_Distance.ipynb   ← must run first (generates the NLD file used by its own Section 1+)
   LexStat_Analysis.ipynb
   LexStat_Cognacy.ipynb
   PanPhon_Analysis.ipynb
   PanPhon_Cognacy.ipynb        ← contains all bug fixes; use this for final PanPhon results
   ```
5. All output files and figures will be written to the `output/` directory automatically.

> The `Levenshtein_Distance.ipynb` notebook is self-contained: Section 0 computes raw edit distances and also generates the normalized distance file (`data/Pair_Wise_Normalized_Edit_Distance.xlsx`) that Sections 1–18 of the same notebook consume. No inter-notebook dependency exists for LexStat or PanPhon.

---

## Output Summary

Running all five notebooks end-to-end produces:

- **2 Excel files** (raw and normalized edit distances)
- **17 SVG figures** organized across four subdirectories, covering dendrograms, distance heatmaps, pairwise similarity bars, language centrality charts, cognate rate curves, category-level analyses, and PSI comparisons

---

## Notes

- The `LexStat_Cognacy.ipynb` threshold sweep (`runs=100` per threshold, six thresholds) is the most computationally intensive step and may take 15–30 minutes depending on hardware.
- The `LexStat_Analysis.ipynb` scorer with `runs=1000` typically takes 2–3 minutes.
- PanPhon notebooks are fully CPU-bound and run in a few minutes each.
- If any PanPhon notebook reports unknown segments, those segments are assigned a neutral penalty of 0.5 rather than failing; the set of unknown segments is printed at startup.

---

## Languages

| Language | Family | Region |
|---|---|---|
| Galo | Tani, Trans-Himalayan | Arunachal Pradesh, India |
| Nyishi | Tani, Trans-Himalayan | Arunachal Pradesh, India |
| Mising | Tani, Trans-Himalayan | Assam & Arunachal Pradesh, India |
| Adi | Tani, Trans-Himalayan | Arunachal Pradesh, India |
| Tagin | Tani, Trans-Himalayan | Arunachal Pradesh, India |
| Apatani | Tani, Trans-Himalayan | Arunachal Pradesh, India |

---

## Acknowledgment 

This project has been developed as part of the course titled “Computational Linguistics/Natural Language Understanding (HSL7702)” at Indian Institute of Technology Delhi. I extend my sincere gratitude to my course instructor Prof. Ashwini Vaidya for her valuable guidance, feedback, and consistent encouragement throughout the course of this work.
I am also deeply grateful to all the speakers of Tani languages in Arunachal Pradesh who helped in offering the comparative lexical data used in this study. I extend my sincere gratitude to them for providing their time, knowledge, and linguistic intuitions in the data collection process. 
Moreover, the open-source tools that buttress this project, that is, LingPy, PanPhon and NLTK, are the result of sustained effort by their respective development and research communities, without which this project would not have been feasible at all.


## References

- Tadmor, U. (2009). Loanwords in the world's languages: A comparative handbook. De Gruyter Mouton.
- List, J.-M. (2012). LexStat: Automatic detection of cognates in multilingual wordlists. *Proceedings of the EACL 2012 Workshop on Language Technology for Cultural Heritage, Social Sciences, and Humanities*, 117–125.
- Mortensen, D. R., Littell, P., Bharadwaj, A., Goyal, K., Dyer, C., & Levin, L. (2016). PanPhon: A resource for mapping IPA segments to articulatory feature vectors. *Proceedings of COLING 2016*, 3475–3484.
- Swadesh, M. (1952). Lexico-statistic dating of prehistoric ethnic contacts. *Proceedings of the American Philosophical Society*, 96(4), 452–463.

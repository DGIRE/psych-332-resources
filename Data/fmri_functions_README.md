# fmri_functions.csv — Neurosynth association scores for the course regions

*Replaced December 2026. The previous table covered 51 regions and its processing was not recorded; this one
covers all 62 course regions and is fully documented below.*

## What the file holds

- **Rows:** all 62 course brain regions (column `Row`).
- **Columns:** 50 Neurosynth terms, written in camelCase (`decisionMaking` = "decision making",
  `defaultMode` = "default mode", `eyeMovements` = "eye movements", `heartRate` = "heart rate",
  `theoryMind` = "theory mind", `workingMemory` = "working memory", `episodicMemory` = "episodic memory",
  `emotionRegulation` = "emotion regulation", `selfReferential` = "self referential").
  - The first 30 (`addiction` … `vision`) are the original course terms.
  - 20 were added on 3 December 2026 after a screen for clear, non-redundant maps: `social`, `learning`,
    `workingMemory`, `semantic`, `action`, `encoding`, `object`, `speech`, `motion`, `anxiety`, `loss`,
    `episodicMemory`, `sentence`, `emotionRegulation`, `selfReferential`, `music`, `sad`, `conditioning`,
    `autobiographical`, `disgust` (see "New fMRI Term Candidates Report").
- **Values:** mean positive Neurosynth **association-test z-score** (4 decimals). Larger = activation in that
  region is more *specifically* reported for the term across the fMRI studies Neurosynth indexes.
  0 = no specific association (the map is zero or negative there).
  - Range 0 to about 10; 896 of the 3,100 cells are exactly 0.
  - The spread differs from term to term, so compare regions **within** a term.

## How it was made

1. For each term, the association-test z map (2 mm MNI) was downloaded from neurosynth.org
   (`/api/analyses/<term>/images/`).
2. Around each Allen tissue sample in `brain_df.csv` (its MNI coordinate), the positive part of the map was averaged
   over an 18 × 18 × 18 mm cube (9 × 9 × 9 voxels of 2 mm), centred on the sample.
3. Sample values were averaged over the samples in each course region, using the same region definition as the gene
   table (the Brain Map IDs in `gene_expression.csv`).

The pre-drawn maps in `fmri-maps/` were redrawn from this table (Blues scale, 0 to the term's largest regional value).

**Agreement with the previous table:** per-term Spearman correlation over the 51 regions both tables share: median
0.59 (range 0.17–0.88). Regional rankings therefore shift for some terms.

## Number of studies per term

`fmri_term_info.json` gives, for each term, the Neurosynth term name, the number of studies in its meta-analysis
(72 for heart rate to 2,744 for memory) and its neurosynth.org page. The Data Analysis page shows the count in the
fMRI Explorer, and the Brain Explorer shows it on each function card. Terms with fewer than about 150 studies give
noisier maps.

## Note on the cerebellar nuclei

The dentate, fastigial and interposed nuclei share one label (243) in the course map and the same Allen tissue
samples, so their fMRI values are identical in every column.

## How to use it

- Read a term's values as a **ranking** of regions ("which regions are most specifically associated with *pain*?").
- A value of 0 does not mean "no activity": it means the term is not *specifically* associated with that region.
- Neurosynth extracts coordinates and terms from papers automatically, and its database is no longer updated; the
  site is in minimal maintenance. New custom meta-analyses are done in Neurosynth Compose
  (https://compose.neurosynth.org; Kent et al., 2026, *Imaging Neuroscience* 4, https://doi.org/10.1162/IMAG.a.1114).

## How to cite

Yarkoni, T., Poldrack, R. A., Nichols, T. E., Van Essen, D. C., & Wager, T. D. (2011). Large-scale automated
synthesis of human functional neuroimaging data. *Nature Methods, 8*, 665–670. https://doi.org/10.1038/nmeth.1635

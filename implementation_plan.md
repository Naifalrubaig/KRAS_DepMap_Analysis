```
# Implementation Plan

## Research Question
Are cancer cell lines with activating KRAS mutations more dependent on KRAS than KRAS wild-type cell lines?

## Hypothesis
KRAS-mutant cell lines will have more negative KRAS gene-effect scores, indicating greater dependency on KRAS.

## Data Source
DepMap Public 26Q3 (September 2026).
https://depmap.org/portal/

Input files:
- CRISPRGeneEffect.csv
- OmicsSomaticMutations.csv
- OmicsSomaticMutationsMatrixHotspot.csv
- Model.csv

All datasets are stored in ~/P00_Final_Project_Data/.

## Analysis Workflow
1. Load the required datasets using Python.
2. Extract KRAS gene-effect scores and mutation information.
3. Classify cell lines by KRAS mutation status using variant annotations and verified mutation coverage.
4. Merge datasets using ModelID.
5. Check for duplicates, missing values, and group sizes.
6. Compare KRAS gene-effect scores using a Wilcoxon rank-sum test.
7. Perform linear regression to account for cancer lineage.
8. Generate a box plot comparing the two groups.

## Expected Output
A box plot showing KRAS gene-effect scores in KRAS-mutant and wild-type cell lines, with statistical results.

## Reproducibility
The Python code will be documented and executed in CoCalc. The code, README, implementation plan, and AI prompt history will be included in a public GitHub repository.

## Human and AI Contributions
The student selected the project scope and approved the inclusion of all eligible cancer lineages. AI will assist with coding and troubleshooting. The student will review the analytical decisions and interpret the results.



## Final Analytical Decisions

- DepMap Public 26Q3 was selected as the data source.
- Default mutation profiles were used to avoid duplicate sequencing records.
- KRAS-mutant cell lines were identified using DepMap hotspot annotations and variant-level mutation records.
- Wild-type cell lines had a hotspot score of zero and no recorded KRAS variant in the default mutation profile.
- Cell lines with uncertain mutation status or missing relevant information were excluded.
- All eligible cancer lineages were included.
- Linear regression with HC3 robust standard errors was used to account for cancer lineage and unequal variability between groups.
- Statistical significance was defined as p < 0.05.

## Analysis Outcome

The final dataset included 1,348 cancer cell lines from 30 cancer lineages: 209 KRAS-mutant and 1,139 wild-type cell lines.

The final figure was saved as results/KRAS_boxplot.png.

## Limitations

Mutation classification depends on available DepMap annotations. The absence of a recorded KRAS variant does not guarantee the absence of all possible mutations. Cancer cell line findings may not directly translate to patient tumors.


```


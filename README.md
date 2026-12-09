
# KRAS Dependency in Cancer Cell Lines Using DepMap

BIOM 5350 Final Project
Author: Naif Alrubaig

## Project Overview

This project investigates whether KRAS-mutant cancer cell lines are more dependent on KRAS than wild-type cell lines and whether this association remains significant after accounting for cancer lineage.

## Repository Contents

- analysis.ipynb: Python notebook containing data processing, quality control, statistical analysis, and visualization.
- implementation_plan.md: Analytical workflow and methodological decisions.
- AI_prompt_history.md: AI-assisted project development and prompt history.

## Data Source

DepMap Public 26Q3 (September 2026).
https://depmap.org/portal/data_page/

The following input files are stored in ~/P00_Final_Project_Data/ in CoCalc:

- CRISPRGeneEffect.csv
- Model.csv
- OmicsSomaticMutations.csv
- OmicsSomaticMutationsMatrixHotspot.csv

## Software Requirements

- Python 3
- pandas
- scipy
- statsmodels
- matplotlib

## How to Run the Analysis

1. Clone this repository into the CoCalc home directory.
2. Ensure all four CSV files are available in ~/P00_Final_Project_Data/.
3. Open analysis.ipynb using the Python 3 (Sage) kernel.
4. Restart the kernel and run all cells sequentially.

No changes to the input data paths are required.

## Output

The analysis generates a box plot comparing KRAS gene-effect scores between mutant and wild-type cancer cell lines.

The figure is automatically saved to:

results/KRAS_boxplot.png

Statistical results and quality control summaries are displayed within the notebook.

## Main Findings

The analysis included 1,348 cancer cell lines from 30 cancer lineages. KRAS-mutant cell lines demonstrated greater KRAS dependency than wild-type cell lines, and the association remained statistically significant after adjusting for cancer lineage.

## AI Disclosure

This project was conducted using a Human+AI approach.
AI assisted with analytical planning, code development,
and troubleshooting.

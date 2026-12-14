# Cancer Gene Expression Analysis

This project explores gene expression profiles across five cancer types and compares k-NN classification using raw versus variance-filtered features in R.

## Repository Structure
- `analysis.rmd` and `analysis.html`: Main R Markdown report and knitted self-contained HTML output.
- `data/`: Contains `labels.csv` (`data.csv` is stored locally and excluded from GitHub via `.gitignore`).
- `figures/`: Generated PDF plots from exploratory analysis, PCA, and k-NN comparisons.
- `results/`: Exported CSV tables and `sessionInfo.txt`.

## How to Run
1. Place `data.csv` and `labels.csv` inside the `data/` folder.
2. Open the project in RStudio and knit `analysis.rmd` (requires `ggplot2`, `class`, `caret`, `patchwork`, `rmarkdown`, and `knitr`).
3. Reproducibility is controlled with `set.seed(42)`, and software versions are recorded in `sessionInfo.txt`.

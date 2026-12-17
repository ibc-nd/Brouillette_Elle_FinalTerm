#Cancer Gene Expression Analysis
Elle Brouillette for Intro to Biocomputing (BIOS 30318)

This project explores gene expression profiles across five cancer types (BRCA, COAD, KIRC, LUAD, and PRAD) 
And compares k-NN classification using raw vs. variance-filtered features in RStudio.

##Repository structure:
- `analysis.rmd` and `analysis.html` are the main R Markdown work and knitted HTML output.
- `data/` subdirectory contains `labels.csv` (`data.csv` is stored locally and excluded via .gitignore).
- `figures/` subdirectory contains the generated PDF plots requested, as well as a plot for the k-NN comparisons (I wanted to show my output). 
- `results/` subdirectory contains the exported CSV tables and `sessionInfo.txt`.

##Pandoc is required along with these RStudio packages:
- ggplot2 
- class 
- caret 
- patchwork 
- rmarkdown 
- knitr

##Instructions
1. Download `data.csv` from class Canvas (too big of a file for GitHub) and place inside the `data/` folder.
2. Open the project in RStudio and knit `analysis.rmd`.
3. Reproducibility is controlled with `set.seed(42)`, and software versions are recorded in `sessionInfo.txt`.

# Implementation and reproducibility notes

1. The original uploaded notebook contains several alternative/revised training cells and some diagnostic or manually populated result/visualization cells. This repository notebook uses the revised SRideFHNet pipeline (the supplied notebook's revised implementation cell) as the primary implementation path.
2. The published Table 1 values are stored in `published_results_reference.csv` only. They are not injected into training code or generated predictions.
3. The dataset supplied for this preparation was inspected: 252,000 rows, 13 columns, target `risk_flag`, class counts 221,004 (0) and 30,996 (1), no missing values in the inspected copy.
4. The dataset is not included in this repository package. Check its licence before public redistribution.
5. A successful notebook execution and a comparison of computed metrics against the paper table are still required before claiming exact reproducibility.
6. The ROA block in the supplied implementation is a custom population-based parameter refinement procedure. Do not describe it as a canonical implementation of the original Rider Optimization Algorithm unless the method is validated against the cited algorithm definition.

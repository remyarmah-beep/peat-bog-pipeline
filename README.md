Multivariate statistical analysis built in **R** and **R Markdown** using `FactoMineR`, covering two case studies:
1. **Principal Component Analysis (PCA)** on *Sphagnum* moss biochemistry to reproduce and validate findings from Bengtsson et al. (2018).
2. **Correspondence Analysis (CA)** on 2018 French vocational education enrollments across national academies.

> **Live Report (in French):** [View the rendered HTML report](https://remyarmah-beep.github.io/peat-bog-pipeline/) *(enabled via GitHub Pages)*

---

## Tech Stack

- **Language:** R
- **Reporting:** R Markdown (`knitr`, HTML output)
- **Statistical Modeling:** `FactoMineR` (`PCA`, `CA`)

---

## Project Overview & Key Findings

### 1. *Sphagnum* Moss Biochemistry & Peat Bog Quality (PCA)
- **Objective:** Evaluate the biochemical composition and litter quality of peat bogs across 90 samples (15 *Sphagnum* species) and cross-check the results against Bengtsson et al. (2018, *Plant Soil*).
- **Methodology:** Computed pairwise correlation matrices on 7 biochemical variables, handled missing values, and ran a PCA on 5 active quantitative variables (*holocellulose, sphagnan, soluble phenolics, total Klason lignin, CEC*) with species and subgenus (`section`) projected as qualitative supplementary variables.
- **Key Findings:**
  - Identified a **sign discrepancy** in Table 3 of the source article for the correlation between holocellulose and total Klason lignin.
  - The first two principal components capture **73.58%** of total variance (**51.08%** on Dim 1, **22.50%** on Dim 2).
  - Clear biochemical separation by subgenus: ***Acutifolia*** clusters on the right (rich in sphagnan, CEC, total Klason lignin, and soluble phenolics), ***Cuspidata*** on the left (low in those metabolites), and ***Sphagnum*** at the bottom (lower holocellulose content).

### 2. French Vocational Education Demographics in 2018 (CA)
- **Objective:** Map the relationship between vocational diploma tracks and geographic academies across France using public Ministry of Education open data.
- **Methodology:** Filtered 2018 enrollments (**29,659 records**), built a contingency table crossing **9 diploma types** by **36 academies**, removed empty categories (*Normandie*, which had 0 records in 2018), and ran a Correspondence Analysis.
- **Key Findings:**
  - The first factorial plane captures **84.15%** of total inertia (**65.13%** on Dim 1, **19.02%** on Dim 2).
  - **Paris** stands out sharply on the left side alongside arts diplomas (supported by a high $\cos^2$ quality of representation), contrasting with CAP tracks positioned on the opposite side of the axis.

---

## Repository Structure

```text
peat-bog-pipeline/
├── analysis.Rmd    # Full R Markdown source code and French analysis report
├── index.html      # Self-contained knitted HTML report (served via GitHub Pages)
└── README.md       # Project documentation

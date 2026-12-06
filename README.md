# Clustering SWAN-SF Active Regions to Find Flare-Risk Patterns

**CS 5830/6830 final project · Abinash Pant and Rubash Mali**

## What this is

Large solar flares are rare, but their effects reach satellites, navigation
systems, and power infrastructure. This project asks: without ever using
flare labels, can unsupervised clustering of SHARP magnetic active-region
data find groups with a much higher later flare rate -- and, if so, is that
grouping actually more useful than the obvious simple alternatives (a
single-parameter ranking rule, or a plain logistic regression)?

**Stakeholders:** the intended audience is data scientists and space-weather
forecasting teams who work with SHARP magnetic-parameter data -- not the
general public. The project's headline finding is a stakeholder-facing
recommendation, not just a number: see `docs/report.md` Section 1.1 and the
Discussion (Section 5), and slides 2 and 7 of `pptx/final_presentation.pptx`.

**Headline result.** Weighted k-means at K=48, fit on 2010-2013 data only,
selects a cluster that reaches 15.2x M/X-flare enrichment on 2013-2018
held-out data (95% CI 10.2x-21.8x) -- a real signal. But at a matched
held-out selection mass, that cluster is **beaten by every simpler baseline
tested**: a single SHARP parameter (TOTUSJH) reaches 21.4x, and a plain
weighted logistic regression on the same features reaches 26.8x (AUC 0.97).
The project's conclusion is that unsupervised clustering is not the method
that best captures this signal -- a supervised model, or even a one-line
ranking rule, does better. See `docs/report.md` Section 4.4 / `docs/final_report.pdf`
Section 4 for the full comparison.

## Repository layout

```
final_project/
├── README.md              this file
├── requirements.txt       Python dependencies
├── code/
│   └── swan_sf_clustering.ipynb   the analysis notebook (run this)
├── data/
│   ├── README.md          data source, format, and partition coverage
│   └── p1.npz ... p5.npz  SWAN-SF partitions (included, ~319 MB total)
├── docs/
│   ├── report.md          full write-up, all sections, tables, and figures inline
│   ├── final_report.pdf   rubric-formatted submission (source: final_report.tex)
│   ├── final_report.tex
│   ├── figures/           plots the notebook generates (and the report cites)
│   └── results/           result tables (CSV/JSON) the notebook generates
└── pptx/
    └── final_presentation.pptx   6-minute class presentation
```

## How to use this

1. **Install dependencies** (Python 3.10+ recommended; verified on 3.12):
   ```
   pip install -r requirements.txt
   ```
2. **Run the notebook.** The data is already included in `data/`, so no
   download step is needed.
   ```
   cd code
   jupyter nbconvert --to notebook --execute --inplace swan_sf_clustering.ipynb
   ```
   or open `code/swan_sf_clustering.ipynb` in Jupyter/VS Code and "Run All".
   Run it **from the `code/` directory** (or open it there) so it finds
   `../data/` and writes `../docs/figures/` and `../docs/results/`
   automatically. A full run (all five K values, the region-level bootstrap,
   both baselines, the seed-stability sweep, and the Gaussian-mixture check)
   completes in under a minute on a standard machine.
3. **Read the report.** `docs/report.md` is the full write-up with every
   table and figure inline; `docs/final_report.pdf` is the shorter,
   rubric-formatted individual submission. Both cite the same frozen
   `docs/results/*.csv` and `docs/figures/*.png` shipped in this repo.
4. **The presentation** is `pptx/final_presentation.pptx`, built for the
   6-minute class talk: motivation and stakeholders, method, the headline
   clustering result, the decisive baseline comparison, robustness checks,
   and the stakeholder takeaway.

### A note on exact reproducibility

K-means' final cluster assignment is sensitive to the floating-point
execution environment (BLAS build, thread count). Re-running the notebook on
different hardware reproduces the same *qualitative* conclusion -- simple
baselines beat the k-means cluster at a matched selection mass -- but can
shift the exact enrichment multiples by several points, because the "top"
cluster is chosen by a small-mass argmax over many near-tied candidates. The
`docs/results/` and `docs/figures/` included here are the frozen numbers
this report describes; see `docs/report.md` Limitation 7 for detail.

## Before pushing to GitHub

Both `docs/report.md` and `docs/final_report.tex`/`.pdf` have a placeholder
for the GitHub repository URL (the course checklist asks for it). After
pushing this folder to your own GitHub account:

1. Replace the `[TODO: ...]` placeholder near the top and near the end of
   `docs/report.md`.
2. Replace the two `\textcolor{red}{\textbf{[...]}}` placeholders in
   `docs/final_report.tex`, then recompile: `pdflatex final_report.tex` (run
   twice) to regenerate `docs/final_report.pdf`.

## Team and individual contribution

| Team member | Responsibilities |
|---|---|
| **Abinash Pant** (data and modeling lead) | Data loading/weights/features; k-means sweep and chronological evaluation; active-region bootstrap intervals; Gaussian-mixture check. |
| **Rubash Mali** (baselines, visuals and presentation lead) | Size and logistic-regression baselines; seed-stability check; PCA and physical-profile figures; slides and class presentation. |

Per course policy, final write-ups are submitted individually; `docs/report.md`
and `docs/final_report.pdf` are Abinash Pant's individual write-up (see
Section 9 of the report for the full division of labor and individual
contribution statement).

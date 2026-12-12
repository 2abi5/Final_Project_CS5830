# Clustering SWAN-SF Active Regions to Find Flare-Risk Patterns

**CS 5830 final project · Abinash Pant and Rubash Mali**

Code, data and results for our final project. The written reports are submitted
separately through the course; this repository holds the analysis behind them.

## The question

Major solar flares disrupt satellites, radio and navigation, but they are rare:
only about 1.9% of SWAN-SF's 331,185 twelve-hour active-region windows are
followed by an M- or X-class flare within a day. A forecasting team cannot watch
every region, so a useful method must point to a small set of windows where
flares are much more likely than average.

We asked whether unsupervised clustering of SHARP magnetic summaries finds such
a set without ever using flare labels to fit, and whether that grouping beats
the obvious simpler alternatives when every method flags about the same share of
windows.

**Stakeholders.** Space-weather forecasters and the data scientists who build
risk-flagging tools on SHARP data. They need to know whether clustering is worth
adding to a pipeline, or whether a one-line ranking rule already does the job.

## Headline result

Weighted k-means at K = 48, fit on 2010–2013 (partitions P1–P2) with no flare
labels, selects a cluster that reaches **15.2× the base M/X rate** on 2013–2018
regions it never saw (95% region-bootstrap interval 10.2–21.8×). The signal
holds in each later period, across five random seeds (ARI 0.67, 14.3–16.6×) and
in a 48-component Gaussian mixture (13.0×). It is real.

But with cut-offs matched on the fit data, every simpler method does better:

| Method (cut-off frozen on 2010–2013) | Held-out share flagged | M/X rate | Enrichment |
|---|---:|---:|---:|
| Weighted logistic regression, 48 features | 1.13% | 57.0% | **26.9×** |
| Rank by mean TOTUSJH | 1.65% | 45.2% | 21.4× |
| Rank by mean USFLUX | 1.65% | 40.5% | 19.1× |
| k-means cluster 35, K = 48 | 1.29% | 32.1% | 15.2× |
| Gaussian mixture component, K = 48 | 1.23% | 27.4% | 13.0× |

Flare risk rises along one direction in feature space, which a ranking follows
and a single cluster only partly covers. The conclusion: to flag high-risk
active regions from SHARP summaries, start with a ranking rule or a classifier,
not with clustering. Use clustering to describe active regions instead.

The lasting contribution is the comparison protocol: weights carried through
every step, a split by both time and active region, cut-offs fixed on past data
so methods are compared at matched shares, and confidence intervals that
resample whole regions rather than windows.

## Repository layout

```
├── README.md
├── requirements.txt
├── code/
│   └── swan_sf_clustering.ipynb   the whole analysis (run this)
├── data/
│   ├── README.md                  source, format and partition coverage
│   └── p1.npz ... p5.npz          SWAN-SF partitions (~319 MB)
└── docs/
    ├── results/                   result tables the notebook writes (CSV/JSON)
    └── figures/                   plots the notebook writes
```

`docs/results/` and `docs/figures/` are the frozen outputs our reports cite by
name, so the numbers in the write-ups can be checked against them directly.

## Running it

Python 3.10+ (verified on 3.12).

```bash
pip install -r requirements.txt
cd code
jupyter nbconvert --to notebook --execute --inplace swan_sf_clustering.ipynb
```

Or open `code/swan_sf_clustering.ipynb` and Run All. Run it **from `code/`** so
it finds `../data/` and writes `../docs/figures/` and `../docs/results/`. The
data is included, so no download step is needed. A full run — the K sweep, the
region-level bootstrap, the baselines, the seed sweep, the Gaussian mixture and
the weighted e-means section — takes about a minute on a normal machine.

Seeds are fixed: 42 for k-means and the logistic regression; 7, 13, 99 and 2026
for the seed check; 123 for the pooled bootstrap (123 + K across the sweep, and
321, 328, 335 for the three held-out periods); 10000–10199 for the e-means
voting.

### A note on exact reproducibility

The high-risk cluster is chosen by an argmax over many near-tied small clusters,
so a different BLAS build or thread count can select a different one and move
the reported enrichment by a point or two — the same spread the five-seed check
shows (14.3–16.6×). The qualitative result does not change: the simpler
baselines beat the cluster at a matched share. The files in `docs/results/` and
`docs/figures/` are the frozen numbers our reports describe.

## Team

| Team member | Work |
|---|---|
| **Abinash Pant** (data and modeling lead) | Data loading and partition audit; sampling weights and the 48 features; weighted k-means sweep and held-out scoring by period; region-level bootstrap; Gaussian-mixture comparison |
| **Rubash Mali** (baselines, e-means and presentation lead) | Matched-share ranking and logistic-regression baselines; seed-stability check; PCA and magnetic-profile analyses; weighted e-means with the voting study; slides |

Sections 3.4 and 4.3 of the report hold work by both of us. We reviewed each
other's code and results and presented together.

Per course policy, final write-ups are individual: each of us submits our own.

## Data

SWAN-SF, Harvard Dataverse, DOI [10.7910/DVN/EBCFKM](https://doi.org/10.7910/DVN/EBCFKM)
(Angryk et al., 2020, *Scientific Data* 7, 227). The `.npz` files here are a
compact repackaging of the official partitions: every flaring window is kept and
35% of the flare-quiet windows, with inverse-probability weights in the code
correcting for that. See [`data/README.md`](data/README.md).

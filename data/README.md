# Data

Five compact partition files from the **SWAN-SF** dataset:

```
p1.npz   p2.npz   p3.npz   p4.npz   p5.npz
```

**Source:** Harvard Dataverse, SWAN-SF, DOI [10.7910/DVN/EBCFKM](https://doi.org/10.7910/DVN/EBCFKM).
These `.npz` files are a compact re-packaging of the official SWAN-SF partitions
(not a different dataset): one row per active-region time window, with the
original 60-step, 12-minute-cadence series over 24 SHARP magnetic parameters
kept in full for every flare-class row, and a 35% random sample of the
flare-quiet (`FQ`) rows kept to control file size. The analysis code corrects
for that subsampling with inverse-probability weights (see
`docs/report.md`, Section 2).

## Array format

Each `pN.npz` contains:

| Key | Shape | Description |
|---|---|---|
| `X` | `(n_rows, 60, 24)` | 24 SHARP parameters over a 60-step window |
| `cls` | `(n_rows,)` | strongest flare class label for the row (`FQ`, `B`, `C`, `M`, `X`) |
| `ar` | `(n_rows,)` | active-region identifier |
| `start` | `(n_rows,)` | window start timestamp |
| `params` | `(24,)` | the SHARP parameter names, in column order |
| `rates` | scalar JSON string | the retention rate used per class label (for the inverse-probability weights) |

## Partition coverage

| Partition | Date range | Role in the analysis |
|---|---|---|
| P1 | 2010-05-01 – 2012-03-12 | Fit (clustering, feature standardization) |
| P2 | 2012-03-03 – 2013-10-28 | Fit (clustering, feature standardization) |
| P3 | 2013-10-17 – 2014-06-14 | Held-out evaluation |
| P4 | 2014-06-02 – 2015-03-18 | Held-out evaluation |
| P5 | 2015-03-07 – 2018-08-16 | Held-out evaluation |

No active region appears in both the fit partitions (P1+P2) and the held-out
partitions (P3–P5).

## Size

~319 MB total (p1: 75 MB, p2: 88 MB, p3: 43 MB, p4: 50 MB, p5: 76 MB). All
five files are included in this repository so the notebook in `code/` runs
immediately after a clone, with no separate download step.

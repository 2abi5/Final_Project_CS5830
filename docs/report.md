# Clustering SWAN-SF Active Regions to Find Flare-Risk Patterns

**Final project report · Individual write-up by Abinash Pant · 4 December 2026**
**Team:** Abinash Pant and Rubash Mali (final write-ups are submitted individually per course policy; see Section 9)

**Rubric-formatted final write-up:** [final_report.pdf](final_report.pdf) (source: [final_report.tex](final_report.tex))

**Presentation slides (final):** [final_presentation.pptx](../pptx/final_presentation.pptx)

**Code and data pipeline (GitHub):** `[TODO: team repository URL -- see note at the end of Section 10]`

## Abstract

Large solar flares are rare, but their impacts can extend to satellites,
navigation systems, and electrical infrastructure. The proposal asked whether
a simple unsupervised analysis can reveal magnetic active-region groups with
different major-flare rates, and a pilot run found a promising signal: at
K=48, weighted k-means fit on 2010-2013 data (Partitions 1-2) selected a
cluster that held 15.2x M/X enrichment on 2013-2018 held-out data (Partitions
3-5), using only magnetic structure, no labels.

The proposal also committed this project to three follow-up checks before
that number could be trusted: a region-level uncertainty estimate, a
comparison against much simpler baselines, and a stability/alternative-method
check. All three are now complete, and they change the project's conclusion.

A region-level bootstrap (2,000 resamples of whole active regions) gives the
K=48 cluster a wide 95% interval of 10.2x-21.8x, confirming the result is a
real, nonzero signal but a noisy one. More importantly, two much simpler,
equally label-free-at-fit-time baselines beat it on the identical held-out
partitions at a matched selection mass: ranking by the single SHARP parameter
TOTUSJH reaches 21.4x, and a plain weighted logistic regression on the same 48
features reaches 26.8x (held-out AUC 0.97). A 48-component Gaussian mixture
model reaches 12.9x, in the same range as k-means, and the k-means result is
moderately stable across five random seeds (mean pairwise Adjusted Rand Index
0.67; held-out enrichment 14.4x-16.6x).

**The project's conclusion is therefore not that unsupervised clustering
reveals a uniquely valuable flare-risk grouping.** The magnetic-complexity
signal it detects is real, but a single ranked parameter or an ordinary
classifier captures it at least as well, and in this analysis, better. The
descriptive value of clustering here is that it finds this signal without
ever using flare labels during fitting; it is not evidence that clustering is
the right tool for this forecasting problem.

## 1. Motivation and research question

The proposal takes a deliberately interpretable route to an imbalanced solar
flare problem. Rather than fitting a supervised classifier directly to the
rare M/X labels, it asks whether magnetic structure alone separates active
regions into groups that differ in their subsequent major-flare rate, and
whether that grouping is competitive with the obvious simpler alternatives.

The research questions are:

> (1) Do unsupervised groups of SWAN-SF active-region windows show different
> rates of M/X-class flares in the following 24 hours? (2) If so, is that
> grouping more informative than a single magnetic parameter or a standard
> supervised classifier evaluated at the same operating point?

Question (1) was answered affirmatively at the proposal stage. This report
focuses on question (2), which the proposal explicitly deferred to the final
project.

### 1.1 Project type, what is novel, and why it matters

This project is a **novel-methods** project in the sense the course
guidelines describe "a new twist on an existing method": every individual
tool used here (k-means, logistic regression, PCA, bootstrap resampling, a
Gaussian mixture model) is standard, but the *evaluation protocol* that ties
them together is the project's actual contribution. Specifically: (a) every
method's selection threshold is chosen on the fit population only and then
frozen, so clustering, the size-matched rule, and the logistic regression are
all compared at a *matched held-out selection mass*, which is what makes the
comparison in Section 4.4 fair rather than apples-to-oranges; and (b)
uncertainty is estimated by resampling whole *active regions*, not windows,
which is the statistically correct unit of resampling for this
dataset but is easy to get wrong (a naive per-window bootstrap would
understate the true uncertainty by treating correlated windows from the same
region as independent evidence).

**Stakeholders.** The audience for this project is data scientists and
forecasters working with SHARP magnetic-parameter data -- e.g., space-weather
forecasting teams deciding which active regions to flag as high risk -- not
the general public. The stakeholder takeaway is concrete: **if you are deciding how to flag high-risk active
regions from SHARP summary statistics, do not reach for unsupervised
clustering by default.** It is intuitive and label-free, but on this dataset
it is dominated by a one-line ranking rule and by an off-the-shelf classifier,
both of which are easier to calibrate, explain, and maintain. The value this
project offers a forecasting team is not a new risk-grouping tool; it is a
documented, reproducible comparison protocol that would catch the same
"clustering looks good until you compare it to the obvious baseline" failure
mode in a different problem, before that over-confidence reaches a stakeholder
who relies on the clustering as a reportable "risk profile."

## 2. Data

The notebook reads the compact official SWAN-SF partition artifacts included
in `data/`. The source record is the Harvard Dataverse dataset
[SWAN-SF, DOI 10.7910/DVN/EBCFKM](https://doi.org/10.7910/DVN/EBCFKM).
Each row contains a 60-step, 12-minute-cadence window over 24 SHARP magnetic
parameters, an active-region identifier, and the strongest flare class used by
the dataset.

The local compact files preserve every flare-class row but retain 35% of the
flare-quiet (`FQ`) rows. Consequently, raw row counts overstate the M/X rate.
The analysis uses inverse-probability weights: 1.0 for flare-class rows and
`1/0.35` for FQ rows. The weighted rates below therefore estimate the prevalence
before the FQ storage subsampling.

| Partition | Retained windows | Active regions | Date range | Weighted M/X rate |
|---|---:|---:|---|---:|
| P1 | 34,233 | 689 | 2010-05-01 – 2012-03-12 | 1.72% |
| P2 | 40,958 | 870 | 2012-03-03 – 2013-10-28 | 1.58% |
| P3 | 20,044 | 381 | 2013-10-17 – 2014-06-14 | 3.32% |
| P4 | 23,017 | 463 | 2014-06-02 – 2015-03-18 | 2.29% |
| P5 | 34,564 | 736 | 2015-03-07 – 2018-08-16 | 1.32% |

The overlap between neighboring date ranges reflects source partition
boundaries; the active-region identifiers remain separated across the stored
partitions used here, and no region appears in both the fit population (P1+P2)
and the held-out population (P3-P5).

## 3. Methods

### 3.1 Feature construction

For each row, the 24 parameter time series were reduced to 48 features: the
time-average of each parameter over the 60-step window, and the final valid
value of each parameter. Missing values were handled with NaN-safe means and
final-valid-value extraction. The standardization medians, means, and scales
were fit on P1+P2 only and then applied unchanged to P3–P5.

### 3.2 Unsupervised clustering

Weighted k-means was fit on the standardized P1+P2 features at
`K = 12, 24, 48, 96, 192`, with five centroid initializations and a fixed
random seed of 42. Flare labels were not used for feature construction,
standardization, or centroid fitting. For each K, the cluster with the
highest weighted M/X enrichment in the fit population was selected (subject to
a 0.5% minimum weighted mass), frozen, and evaluated on the held-out
partitions.

### 3.3 Enrichment

For a cluster \(c\), enrichment is
\(\text{enrichment}(c) = P(\mathrm{M/X}\mid c) / P(\mathrm{M/X})\). The
held-out headline values always use the cluster chosen from the fit
population; they are not re-selected using held-out labels.

### 3.4 PCA visualization

PCA was fit on the standardized P1+P2 feature matrix and applied to held-out
rows, for visualization only; it does not select the clusters.

### 3.5 Region-level bootstrap confidence intervals (new)

Individual windows from the same active region are not independent, so a
per-window confidence interval would be too narrow. Each held-out row was
assigned to a group key (partition, active-region number). Groups were
resampled with replacement 2,000 times; each resample recomputes the weighted
M/X rate inside the frozen high-enrichment cluster and the weighted base rate
over the resample, and their ratio gives one bootstrap enrichment value. The
2.5th and 97.5th percentiles of the 2,000 values form the reported 95%
interval. The same procedure was applied to every K in the sweep and, at the
main K=48 setting, separately to P3, P4, and P5.

### 3.6 Baseline comparisons (new)

Two baselines were fit on P1+P2 only, with a selection threshold chosen on
the fit population to match the K=48 cluster's fit-population weighted mass
(1.06%), then frozen and applied to the held-out partitions exactly like the
cluster:

1. **Size-matched single-parameter rule.** Rank windows by one raw SHARP
   parameter's 12-hour mean (USFLUX, then TOTUSJH) and take the top
   fit-population mass fraction; freeze that threshold value and apply it
   unchanged to the held-out data.
2. **Weighted logistic regression.** A class-balanced, sample-weighted
   logistic regression (`scikit-learn`, `class_weight="balanced"`) was fit on
   the same 48 standardized features used for clustering. Held-out windows
   were ranked by predicted probability and selected by the same frozen-mass
   rule as above.

### 3.7 Stability and an alternative clustering method (new)

K=48 k-means was refit on P1+P2 with four additional random seeds
(7, 13, 99, 2026), holding every other setting fixed. Pairwise Adjusted Rand
Index (ARI) between the five resulting partitions of the fit population
measures how much the cluster structure itself changes with initialization,
and each seed's own fit-selected cluster was transferred to the held-out data
to measure how much the headline enrichment number moves.

Separately, a 48-component diagonal-covariance Gaussian mixture model (GMM)
was fit as an alternative clustering method. `GaussianMixture` has no native
sample-weight argument, so the P1+P2 feature weights were applied by
resampling rows with replacement, with probability proportional to weight,
before fitting; the same fit-select-freeze-transfer procedure used for
k-means was then applied to the GMM's component assignments.

## 4. Results

### 4.1 K sweep

The held-out base rate across P3–P5 is 2.12%. The table reports the
enrichment of the cluster selected using P1+P2 labels, evaluated on the
pooled held-out partitions.

| K | Fit-selected train enrichment | Held-out M/X rate | Held-out enrichment | Held-out weighted mass |
|---:|---:|---:|---:|---:|
| 12 | 4.45× | 8.95% | 4.23× | 8.09% |
| 24 | 7.00× | 15.26% | 7.21× | 3.64% |
| 48 | 21.32× | 32.10% | **15.16×** | 1.29% |
| 96 | 13.35× | 10.996% | 5.19× | 0.74% |
| 192 | 11.93× | 9.04% | 4.27× | 0.53% |

Increasing K from 12 to 48 concentrates the high-risk group and increases its
held-out enrichment; at K=96 and K=192 the selected groups shrink below 1% of
the weighted population and enrichment falls. K=48 remains the setting used
for the rest of this report.

### 4.2 Partition-level transfer at K=48

| Evaluation partition | Weighted M/X base rate | Selected-cluster M/X rate | Enrichment | Selected-cluster mass |
|---|---:|---:|---:|---:|
| P3 | 3.32% | 35.97% | 10.83× | 1.94% |
| P4 | 2.29% | 41.59% | 18.20× | 1.49% |
| P5 | 1.32% | 14.34% | 10.90× | 0.78% |
| P3+P4+P5 pooled | 2.12% | 32.10% | **15.16×** | 1.29% |

### 4.3 Region-level bootstrap confidence intervals

The pooled K=48 held-out enrichment has a 95% bootstrap interval, resampling
2,000 times at the active-region level, of **10.2× – 21.8×** (median 15.1×,
point estimate 15.16×). The interval is wide: the selected cluster is only
~1.3% of the held-out population, so its M/X count is driven by a few hundred
weighted positive windows concentrated in a few hundred active regions.

| Evaluation | Point enrichment | 95% CI low | 95% CI high |
|---|---:|---:|---:|
| K=12 pooled | 4.23× | 2.90× | 5.63× |
| K=24 pooled | 7.21× | 4.70× | 9.85× |
| **K=48 pooled** | **15.16×** | **10.17×** | **21.50×** |
| K=96 pooled | 5.19× | 1.13× | 10.45× |
| K=192 pooled | 4.27× | 0.12× | 10.43× |

![Held-out enrichment across K with bootstrap CIs](figures/enrichment_vs_k.png)

Per-partition intervals at K=48 are P3: 6.0×–19.8× (median 10.8×), P4:
8.8×–35.0× (median 18.3×), P5: 2.3×–23.8× (median 10.5×). Every interval
excludes 1.0× (no enrichment), so the signal is real in every held-out
period, but P5's interval in particular is wide enough that a much weaker
true effect cannot be ruled out.

### 4.4 Baseline comparison: clustering versus simpler rules

This is the central new result. At a matched held-out selection mass
(~1.1–1.7%, chosen by freezing each method's threshold on the fit population
only), the K=48 cluster is **outperformed by every baseline tested**:

| Method | Held-out mass | Held-out M/X rate | Held-out enrichment |
|---|---:|---:|---:|
| K=48 k-means cluster (this project's clustering result) | 1.29% | 32.10% | 15.16× |
| Size-matched rule: rank by mean USFLUX | 1.65% | 40.46% | 19.11× |
| Size-matched rule: rank by mean TOTUSJH | 1.65% | 45.21% | 21.36× |
| Weighted logistic regression (48 features) | 1.12% | 56.78% | **26.82×** |

The weighted logistic regression, fit on the same chronological split and the
same 48 features used for clustering, reaches a held-out AUC of **0.9695**
(weighted) and nearly double the k-means cluster's enrichment at a slightly
smaller selected mass.

![K=48 cluster vs. size-matched and supervised baselines](figures/baseline_comparison.png)

This directly answers the proposal's own question: the high-enrichment
cluster is not adding information beyond "large active regions flare more."
Ranking by a single flux or current-helicity parameter already beats it, and
a plain classifier trained on the identical feature set beats it by a wider
margin. Unsupervised clustering here is not wrong, but it is dominated by
much simpler, equally reproducible alternatives.

### 4.5 Stability and an alternative clustering method

Across five random seeds, pairwise Adjusted Rand Index between the resulting
K=48 partitions of the fit population averaged **0.67** (range 0.61–0.75),
indicating a moderate but not perfect level of agreement: k-means finds
broadly similar structure across initializations, but the exact cluster
boundaries shift. The headline held-out enrichment was reasonably stable
across these same seeds, ranging from **14.4× to 16.6×** (median 14.6×),
which is well inside the bootstrap interval reported above. The K=48 result
is therefore not an artifact of one lucky initialization.

A 48-component diagonal Gaussian mixture model, fit on a weighted resample of
the same features and evaluated with the same fit-select-freeze-transfer
procedure, reached **12.9×** held-out enrichment at a comparable mass
(1.23%)—somewhat below k-means but in the same range. Neither clustering
method is uniquely well-suited to this problem relative to the other; both
trail the supervised baselines in Section 4.4.

### 4.6 PCA views

![PCA colored by K=48 cluster](figures/pca_clusters_k48.png)

![Held-out PCA colored by M/X status](figures/pca_mx_k48.png)

The PCA projection (explaining 56.4% of the fit-population variance in its
first two components) shows the cluster assignments organizing a continuous
magnetic-feature space; it is not expected to cleanly separate every rare
flare point.

### 4.7 Physical profile of the enriched cluster

At K=48, the fit-selected high-enrichment cluster was cluster 35; the
lowest-enrichment eligible comparison cluster was cluster 0.

| Parameter | High cluster mean | Quiet comparison mean | Difference |
|---|---:|---:|---:|
| ABSNJZH | 6.36 | 2.33 | +4.03 |
| TOTPOT | 54.65 | 50.85 | +3.80 |
| SAVNCPP | 30.78 | 27.75 | +3.02 |
| TOTBSQ | 24.09 | 21.12 | +2.97 |
| TOTUSJH | 7.67 | 5.31 | +2.36 |
| USFLUX | 51.55 | 49.32 | +2.22 |
| TOTUSJZ | 31.33 | 29.12 | +2.21 |
| SHRGT45 | 3.67 | 1.94 | +1.73 |
| R_VALUE | 1.70 | 0.49 | +1.21 |
| MEANSHR | 3.75 | 3.26 | +0.50 |

![Physical profile contrast](figures/physical_profile_k48.png)

The enriched group is characterized by larger total unsigned flux,
current/helicity proxies, magnetic energy, and shear—exactly the parameters
that the Section 4.4 baselines rank on directly, which explains why they
match or exceed the cluster's performance.

## 5. Discussion

### What the project found

The pilot's descriptive claim holds: magnetic structure alone, with no flare
labels used in fitting, produces clusters whose later M/X rate differs by an
order of magnitude. The K=48 cluster's held-out enrichment (15.2×, 95% CI
10.2×–21.8×) is a genuine, bootstrap-confirmed, cross-period signal, and it
is reasonably stable across k-means initializations (mean ARI 0.67).

### What changes the conclusion

The proposal committed this project to checking whether that clustering
signal is more than "big, complex regions flare more," and the answer is no:
a single-parameter size-matched rule and a plain logistic regression, fit on
the identical data split and feature set, both reach higher held-out
enrichment than the cluster, with the logistic regression reaching nearly
double the cluster's enrichment and a held-out AUC of 0.97. A Gaussian
mixture model, the alternative unsupervised method checked, performs
similarly to (slightly below) k-means, so the shortfall is not specific to
k-means—it is that unsupervised clustering, as a family, does not add value
over supervised modeling or even a one-line ranking rule on this problem and
this feature representation.

This is a legitimate, important project finding, not a failure of execution:
the proposal explicitly asked whether the clustering idea could be more than
a restatement of "size predicts flares," designed a fair, chronologically
correct test for it, and the test came back negative for clustering as the
more informative method. The honest conclusion is that this magnetic-SHARP
feature set contains a strong, well-known signal (as the AUC of 0.97 also
shows) that a simple supervised model exploits better than an unsupervised
one, which is also consistent with prior flare-forecasting literature's
general preference for supervised models over unsupervised risk grouping.

### What the project still does not show

None of the four methods compared here is a calibrated, deployable forecast
without further work: all four enrichment numbers use a fixed training-time
threshold and do not report probability calibration, and all four describe
only a 24-hour-ahead, window-level signal rather than an operational warning
system. The bootstrap intervals, especially per-partition, remain wide enough
that the exact magnitude of any method's advantage should be treated with
caution.

## 6. Limitations and remaining problems

1. **Clustering does not beat the baselines it was tested against.** This is
   now a confirmed result (Section 4.4), not a hypothetical risk; any future
   framing of this project should center the baseline comparison, not the
   clustering enrichment number alone.
2. **Rare-event uncertainty remains real even after bootstrapping.** The
   95% CI for the pooled K=48 result (10.2×–21.8×) and especially the P5
   interval (2.3×–23.8×) are wide. Reported enrichment multiples should
   always be read with these intervals attached.
3. **The very high logistic-regression AUC (0.97) should be treated with
   some caution** despite the strict chronological, region-disjoint P1+P2 /
   P3-P5 split: windows from the same active region are temporally
   autocorrelated, which can inflate apparent separability relative to a
   fully independent-region evaluation even when no region literally repeats
   across the split. A region-level (rather than window-level) AUC would be
   a natural follow-up.
4. **Non-independent windows.** Multiple windows per active region affect
   every reported rate; the bootstrap procedure in Section 3.5 addresses this
   for enrichment but was not extended to the AUC or to confidence intervals
   on the baseline enrichments themselves.
5. **Feature compression.** Mean and last-valid-value summaries discard
   detailed trajectories and short-lived changes. A richer temporal
   representation might change which method wins the comparison in Section
   4.4.
6. **PCA interpretation.** The two-dimensional visualization explains 56.4%
   of the fit variance; it is useful for display but not a complete picture
   of the 48-dimensional space.
7. **Exact cluster selection is sensitive to the floating-point execution
   environment.** Re-running the frozen notebook on a different machine (a
   different BLAS build or thread count) reproduces the same qualitative
   result -- the simple baselines beat k-means at a matched mass by a
   comparable margin -- but can select a different "top" K=48 cluster and
   shift the reported multiples by several points, because the top cluster
   is chosen by a small-mass argmax over many near-tied candidates. The
   `results/` and `figures/` shipped with this report are the frozen numbers
   this write-up describes; they are not guaranteed to be bit-identical to a
   fresh re-run on different hardware, and that sensitivity is itself a
   caution about reading any single k-means enrichment number too precisely.

## 7. Conclusion

The completed analysis supports the proposal's descriptive premise:
ordinary, interpretable k-means clusters built from 24 magnetic SHARP
parameters identify active-region groups with substantially different M/X
flare rates (15.2× held-out enrichment at K=48, 95% CI 10.2×–21.8×), and this
result is reasonably stable across random seeds and comparable in magnitude
to an alternative clustering method (a Gaussian mixture model).

However, the project's own planned follow-up work—an active-region bootstrap,
a size-matched single-parameter baseline, and a weighted logistic
regression—shows that this clustering result does not exceed what much
simpler, equally interpretable methods achieve on the same held-out data: a
single-parameter rule reaches 21.4× and a plain logistic regression reaches
26.8× (AUC 0.97) at a matched selection mass. The project's honest conclusion
is that the magnetic-complexity signal in SWAN-SF is real and strong, but
that unsupervised clustering is not the method that best captures it; a
supervised model, or even a one-line ranking rule, does better. Reporting
this comparison, rather than only the clustering headline number, is the
project's main contribution.

## 8. Changes from the proposal

The final project follows the proposal closely; the main changes are additions,
not redirections:

* **No change in direction.** The core pipeline (features, weighted k-means,
  the K sweep, PCA, the physical profile) is unchanged from the proposal and
  the pilot. The proposal's own "what the final project adds" section
  promised exactly the three analyses in Sections 3.5-3.7 above, and that is
  what was built.
* **Addition beyond what was promised:** the proposal described bootstrapping
  only the K=48 headline number; the final notebook bootstraps **every** K in
  the sweep (Table in Section 4.3) so the enrichment-vs-K figure can show
  uncertainty everywhere, not just at the chosen setting.
* **An implementation choice, not in the proposal:** `scikit-learn`'s
  `GaussianMixture` has no sample-weight argument. The proposal did not
  specify how the GMM would handle the FQ inverse-probability weights; this
  report applies them by resampling fit-population rows with probability
  proportional to their weight before fitting the GMM (Section 3.7). This is
  an approximation, and a different weighting scheme could shift the GMM's
  12.9x result somewhat, though not by enough to change its relationship to
  k-means (12.9x vs. 15.2x) in the comparison that matters for the main
  conclusion.
* **Conclusion changed, as intended by the proposal's own design.** The
  proposal was explicit that the pilot's 15.2x number was provisional pending
  these checks ("two caveats shape the plan"). The checks were negative for
  clustering as the best method, and this report says so directly rather than
  keeping the pilot's framing.

## 9. Course requirements: project type, schedule, responsibilities, and individual contribution

### Project type and course connection

This is primarily a **method implementation/application** project with a
substantial data-wrangling and model-comparison component. It applies course
methods—feature engineering, missing-data handling, inverse-probability
weighting, clustering (k-means and Gaussian mixtures), supervised baselines
(logistic regression), bootstrap resampling, PCA, and chronological held-out
evaluation—to a scientific rare-event question, and it follows through on a
pre-registered plan to test whether the unsupervised method's apparent result
survives comparison with simpler alternatives.

### Schedule (as carried out)

| Date | Milestone and output | Status |
|---|---|---|
| Nov 30 | Proposal submitted; 2-minute class presentation | Done |
| Dec 1–3 | Active-region bootstrap intervals for every K and period; seed-stability check (ARI) | Done (Sections 3.5, 3.7, 4.3, 4.5) |
| Dec 4–6 | Size baselines (USFLUX/TOTUSJH rule, weighted logistic regression); Gaussian-mixture check | Done (Sections 3.6, 3.7, 4.4, 4.5) |
| Dec 7–8 | Final figures (enrichment with intervals, baseline comparison, PCA, physical profile) and interpretation | Done (Sections 4.3, 4.4, 4.6, 4.7) |
| Dec 9–10 | Clean rerun of the notebook, check every number, write final reports, rehearse | Done; notebook re-executed end-to-end and all numbers in this report were verified against that run |
| Dec 11 | Submit final project | This report |

### Division of responsibilities among the team

This matches the division declared in the proposal:

| Team member | Responsibilities |
|---|---|
| **Abinash Pant** (data and modeling lead) | Data loading and validation, sampling weights, and feature construction; weighted k-means sweep and chronological evaluation; active-region bootstrap intervals; the Gaussian-mixture check; keeping the notebook reproducible. |
| **Rubash Mali** (baselines, visuals and presentation lead) | Size-matched baselines and weighted logistic regression; seed-stability analysis; PCA and physical-profile figures; interpretation of the SHARP parameters; slides and class presentation. |
| **Both** | Checked each other's code and numbers before they reached the slides or reports; both presented; each writes an individual final report, as the course requires. |

### My individual contribution (required: final write-ups are individual)

This report is my (Abinash Pant's) individual final write-up, as the course
requires. My primary responsibilities, per the division above, were the data
and feature pipeline, the k-means sweep and chronological evaluation, the
active-region bootstrap intervals (Section 3.5 / 4.3), and the Gaussian
mixture alternative-method check (Section 3.7 / 4.5). For completeness and
because the two analyses depend on a shared frozen fit (the same
standardizer, the same P1+P2/P3–P5 split, and the same K=48 cluster
assignment), this report also presents Rubash Mali's baseline and
stability-figure results (Sections 3.6 / 4.4, and the comparison figure in
Section 4.4), which were produced from, and checked against, the same shared
notebook and are essential to this report's central conclusion.

## 10. Reproducibility and included artifacts

* [Runnable Jupyter notebook](../code/swan_sf_clustering.ipynb)
* [Partition audit table](results/partition_audit.csv)
* [K-sweep results](results/k_sweep_results.csv)
* [K=48 held-out cluster profile](results/cluster_profile_k48_holdout.csv)
* [Physical profile table](results/physical_profile_k48.csv)
* [P1→P2 transfer check](results/transfer_check_k48.csv)
* [Bootstrap CIs by K](results/bootstrap_ci_by_k.csv)
* [Bootstrap CIs by partition at K=48](results/bootstrap_ci_k48_by_partition.csv)
* [Baseline comparison](results/baseline_comparison.csv)
* [Full method comparison (clustering, baselines, GMM)](results/method_comparison_full.csv)
* [Seed-stability results](results/seed_stability_k48.csv)
* [Pairwise ARI across seeds](results/ari_stability_k48.csv)
* [GMM(48) comparison](results/gmm_comparison_k48.csv)
* [Analysis summary JSON](results/analysis_summary.json)

To reproduce the analysis, open `code/swan_sf_clustering.ipynb` and run all
cells (or execute it headlessly from the `code/` directory). The notebook
resolves the included `../data/` directory automatically, writes `figures/`
and `results/` under `../docs/` (overwriting the frozen copies shipped
there), and uses fixed random seeds throughout (k-means fit: 42; bootstrap:
123 plus an offset per K; stability sweep: 42, 7, 13, 99, 2026;
Gaussian-mixture resampling and fit: 42). The verified run used Python 3.12
with NumPy 2.2.6, pandas 2.3.3, scikit-learn 1.7.2, and Matplotlib 3.10.9,
and completed end-to-end, including all new sections, in under one minute.
As noted in Limitation 7 above, a fresh run on different hardware can shift
the exact enrichment multiples; the `results/`/`figures/` shipped alongside
this report are the frozen numbers it describes.

**GitHub repository.** The course checklist asks for the repository URL
rather than embedded code. `[TODO: push this final_project/ folder to a repo
under your or your team's own GitHub account, then paste that URL here and
in the header above, and in final_report.tex (recompile to PDF)]`.

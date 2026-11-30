<p align="center">
  <img src="docs/assets/repository-banner.svg" alt="Robust MCDM research data companion" width="100%" />
</p>

<h1 align="center">Robust MCDM</h1>

<p align="center"><strong>Data availability and numerical reproducibility companion for</strong><br/>
<strong>Cost-Aware Information Acquisition for Certifiably Robust Multi-Criteria Decisions</strong></p>

<p align="center">
  <a href="https://github.com/SunilgarGusai/Robust-MCDM-Information-Acquisition/tree/v1.0.1"><img src="https://img.shields.io/badge/data%20snapshot-v1.0.1-167d87" alt="Data snapshot v1.0.1"/></a>
  <a href="data/"><img src="https://img.shields.io/badge/results-CSV-24785f" alt="CSV results"/></a>
  <a href="MANIFEST.csv"><img src="https://img.shields.io/badge/integrity-SHA--256-416b9b" alt="SHA-256 checksums"/></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/citation-CITATION.cff-455b8c" alt="Citation metadata"/></a>
  <a href="https://orcid.org/0009-0004-0739-4812"><img src="https://img.shields.io/badge/ORCID-author-A6CE39?logo=orcid&amp;logoColor=white" alt="Author ORCID"/></a>
</p>

<p align="center">
  <a href="#study-at-a-glance">Study</a> ·
  <a href="#numerical-evidence">Evidence</a> ·
  <a href="#visual-evidence">Figures</a> ·
  <a href="#reviewer-map">Reviewer map</a> ·
  <a href="#data-availability">Availability</a> ·
  <a href="#citation">Citation</a>
</p>

---

## Study at a glance

When alternative performances and criterion weights are uncertain, acquiring additional information may be costly. The study examines the expenditure needed to certify a strictly robust winner and distinguishes the benefit of sound early stopping from the choice of which score to acquire next.

> **Research question:** When can additional measurement expenditure be avoided without sacrificing a successful robust certificate?

This repository accompanies a manuscript prepared for the *Journal of Decision Science and Optimization*. It is a public research-data companion, not a complete implementation or a copy of the manuscript.

## Numerical evidence

| Budget (credits) | Active | Cheapest-first | Guarded MILP | VOI |
|---|---:|---:|---:|---:|
| 12 | 14 | 9 | 15 | 15 |
| 24 | 17 | 13 | 20 | 22 |
| Unlimited | 31 | 31 | 31 | 31 |

Counts are certified instances out of 50. The separate 300-run guard ablation is post-hoc; it is not an independent validation dataset.

## Visual evidence

<p align="center">
  <img src="figures/figure2_holdout_certification.png" alt="Numerical results from the associated manuscript" width="88%" />
</p>

<p align="center"><sub>Archived manuscript figure; no scientific results have been redrawn or altered.</sub></p>

## Reviewer map

| Evidence or material | Data location |
|---|---|
| Development comparison | [CSV](data/summary_metrics.csv) |
| Finite-outcome comparison | [CSV](data/finite_endpoint_dp_benchmark.csv) |
| Holdout certification rates and costs | [CSV](data/holdout_summary.csv) |
| Individual synthetic evaluations | [CSV](data/holdout_paired_results.csv) |
| MILP versus value of information | [CSV](data/milp_vs_voi_direct.csv) |
| Post-hoc stopping comparison | [CSV](data/ablation_summary.csv) |
| Paired early-stopping outcomes | [CSV](data/paired_ablation.csv) |
| Vehicle-rating illustration | [CSV](data/epa_2025_retrospective_results.csv) |
| Data description | [Data documentation](docs/DATA_DESCRIPTION.md) |
| Figures | [Figure collection](figures/) |
| File integrity | [SHA-256 manifest](MANIFEST.csv) |

## Data availability

The selected machine-readable results support inspection of reported numerical findings and recalculation of summary statistics using standard spreadsheet or statistical software. Start with the relevant CSV in the reviewer map, read its column headings alongside the manuscript, and compare totals or grouped summaries with the reported values.

Research implementation code, raw third-party archives and internal development materials are not distributed. Requests for additional material may be directed to the corresponding author, subject to availability and applicable permissions.

The versioned data snapshot contains the same numerical files as v1.0.0; v1.0.1 improves documentation and visual presentation only.

## Scientific scope and limitations

All acquisition costs are hypothetical credits. The public vehicle-rating illustration is retrospective, not a measurement-purchasing study. Results do not establish universal policy superiority; the strongest demonstrated practical benefit concerns safe stopping under the specified model.

## Citation

Please cite the associated manuscript when available and the versioned data artifact:

> Gusai, S. (2026). *Cost-Aware Information Acquisition for Certifiably Robust Multi-Criteria Decisions — Research data companion*. GitHub, v1.0.1. https://github.com/SunilgarGusai/Robust-MCDM-Information-Acquisition/tree/v1.0.1

See [CITATION.cff](CITATION.cff).

---

<p align="center"><strong>Sunilgar Gusai</strong><br/>
Faculty of Computer Applications, Marwadi University<br/>
Rajkot, Gujarat, India</p>

<p align="center">
  <a href="https://sunilgargusai.github.io/sunilgar-portfolio/">Academic portfolio</a> ·
  <a href="https://github.com/SunilgarGusai">GitHub profile</a> ·
  <a href="https://orcid.org/0009-0004-0739-4812">ORCID</a>
</p>

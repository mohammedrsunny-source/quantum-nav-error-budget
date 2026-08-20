# quantum-nav-error-budget
Reproducible sensor-to-system error budget for quantum-accelerometer-aided navigation on dynamic platforms. Combines real atom-interferometer data and real EuRoC MAV flight data through an executable pipeline to derive feasibility maps, a bottleneck-inversion boundary, and requirement-sensitivity analysis.

# IEEE TIM paper code package (v6 — reviewer-comment revision)

**Note on this supplement (upload-size trimming):** the original
`interferometer_reduced.zip` was 210 MB, over the venue's 200 MB supplement limit. Its
size came almost entirely (502 of 508 MB uncompressed) from `*_streaming_reduced.csv`
files that no script in `code/` reads — `interferometer_audit.py` only counts these
filenames, it never opens their content. In this supplement, those 41 files have been
replaced with small placeholder files of the same name (a one-line note explaining the
omission), while every file that is actually read by the pipeline — all 60 `RTData.txt`,
60 `RotationsData.txt`, 60 `Parameters.txt`, and 89 `AvgRatios` files — is included in
full. `code/run_all.py` was re-run end to end against this trimmed archive and produces
byte-identical CSV outputs to the full archive (verified: 60 RTData files, 17,881
inter-shot intervals, 1.49-s median cadence, and every downstream number in Table
III/`requirement_sensitivity.csv` unchanged). The full, untrimmed archive is available
from the corresponding author on request if a reviewer needs the raw streaming data.

This revision responds point-by-point to reviewer feedback on v5, which said the paper
would be ready to move toward submission if four things changed: the title, the framed
role of the classical baseline, generalization of the single 0.1% accuracy criterion to
several contours, and softening of one atom-interferometer causal claim. All four are
implemented as substantive changes (including new pipeline code and a new figure/table),
not just prose edits:

1. **Title changed** from "...Navigation-Grade Accuracy..." (which implied a stronger,
   demonstrated result than the paper supports) to "A Reproducible Sensor-to-System
   Error Budget for Quantum-Accelerometer-Aided Navigation on Dynamic Platforms," which
   matches what the paper actually delivers.
2. **Role of the classical baseline clarified.** A new subsection (`Role of the classical
   baseline`, Sec. V-A) states explicitly, before any numbers are given, that the EuRoC
   holdover analysis is not a proposed or competing navigation system — its only job is
   to fix a real, data-derived distance-traveled scale from genuine flight dynamics.
   This framing is repeated in the abstract, Discussion, and Conclusion.
3. **0.1% criterion generalized to several contours.** `code/feasibility_maps.py` now
   sweeps four representative accuracy criteria (0.05%, 0.1%, 0.2%, 0.5% of distance
   traveled) instead of one. The feasibility map (Fig. 3) now plots all four contours on
   a widened grid, and a new function `requirement_sensitivity()` produces
   `data/requirement_sensitivity.csv` and manuscript Table III, showing how the
   "already near the requirement" conclusion depends on which criterion is assumed (the
   quantum floor alone already exceeds a 0.05% budget at 10+ s, but consumes under 18%
   of a 0.5% budget at 30 s).
4. **One atom-interferometer claim softened.** The earlier sentence stating outright
   that the reported 24-µg sensitivity "is technically limited by vibration compensation
   rather than rotation itself" is now attributed explicitly to the source's own
   interpretation, with an added caveat that the cited experiment does not report a
   fully isolated error budget separating vibration from rotation-rate effects — see
   Sec. VI and the Limitations subsection.

## What v5 already established
The manuscript text was rewritten from scratch (original wording throughout) around
verified, fully data-derived results, with a bibliography of 30 references, 10 of them
from the target journal, IEEE Transactions on Instrumentation and Measurement. Every
citation was checked against a real, findable source before inclusion — none are
placeholders or invented entries. v6 keeps this bibliography unchanged.

## Manuscript
- `main.tex` — IEEE-style manuscript source (`IEEEtran`, journal mode), written fresh.
- `references.bib` — 30-entry bibliography (10 IEEE TIM, 13 quantum/atom-interferometry,
  2 classical-INS texts, 1 dataset paper, 4 GNSS-denied/VIO/sensor-fusion papers). Every
  entry was verified via search against the publisher, arXiv, or an indexer (dblp,
  PubMed, GPS Solutions, etc.) before being added — see note below.
- `main.pdf` — compiled from `main.tex` + `references.bib` via `pdflatex` → `bibtex` →
  `pdflatex` ×2. Compiles cleanly: 8 pages, zero undefined citations, zero LaTeX errors
  (only harmless underfull-hbox warnings from justified text).

## What changed from the previous package
- The manuscript text is a fresh, original write-up (not an edited copy) targeting IEEE
  TIM's scope and conventions, built around the same pipeline-verified numbers as before.
- Bibliography grew from 8 to 30 references. Categories: IEEE TIM inertial/quantum
  sensing and estimation papers (10), atom-interferometry/quantum-sensing literature
  (13), classical INS/GNSS-denied navigation and VIO literature (6), and the EuRoC
  dataset paper (1).
- The earlier `moussa2026` FET-conference citation from prior drafts was **dropped**: it
  could not be independently verified against a real conference record during this
  revision, so it was not carried forward or replaced with an unverified substitute.
- All numeric claims in the text (classical drift, quantum cadence, feasibility/
  bottleneck-inversion/probability figures) were re-checked against a fresh run of
  `code/run_all.py` before being written into the manuscript, so the abstract, tables,
  and figures are mutually consistent by construction rather than by manual proofreading.

## Bundled reduced data
- `bundled_archives/euroc_reduced.zip` — EuRoC MH01–MH05 200-Hz IMU + Leica position.
- `bundled_archives/interferometer_reduced.zip` — Raman run summaries + RTData logs.

The two experiments were acquired independently; the paper does not claim an integrated
quantum-UAV flight experiment.

## Reproducibility code
- `code/euroc_audit.py` — EuRoC sample timing, overlap, path length (Table I).
- `code/classical_outage_benchmark.py` — moving-window IMU-only holdover benchmark.
- `code/interferometer_audit.py` — inventories the interferometer archive.
- `code/interferometer_cadence.py` — derives the 1.49-s quantum cadence from RTData.
- `code/quantum_noise_propagation.py` — standalone acceleration-noise propagation check.
- `code/reproduce_consolidated_figures.py` — recomputes the benchmark + cadence, then
  regenerates the 8-column `consolidated_benchmark.csv` and the two summary figures.
- `code/feasibility_maps.py` — regenerates the Sec. VII/VIII feasibility grid (now swept
  across four accuracy criteria), bottleneck-inversion map, Monte Carlo/analytic
  probability table, and the new `requirement_sensitivity.csv` (Table III: quantum-floor
  budget consumption across all outage durations × all four accuracy criteria) + figures.
- `code/run_all.py` — runs the full chain in dependency order.

## Reproduction sequence

```bash
python3 code/run_all.py
```

or step by step:

```bash
python3 code/euroc_audit.py
python3 code/interferometer_audit.py
python3 code/interferometer_cadence.py
python3 code/reproduce_consolidated_figures.py
python3 code/feasibility_maps.py
```

To recompile the manuscript itself (requires `texlive-publishers` for `IEEEtran.cls`):

```bash
pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
```

## Before submission
- Insert the corresponding-author email in `main.tex`.
- Re-check the qualified novelty/priority claim against the latest literature.
- Confirm current IEEE TIM author instructions and page/word limits.
- Double-check reference [17] (Delmerico & Scaramuzza, ICRA 2018) and any other
  conference-proceedings entries against IEEE's exact required citation format, since
  page numbers for ICRA proceedings papers are sometimes assigned late.

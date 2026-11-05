# Validation

This page summarizes the real-data validation performed for MaMaMIA 0.1.0 and
the benchmark conditions behind the published numbers. The source report is
`test_data/introgression-study/report/real-data-validation-report.md` in the
repository.

## What was tested

| Item | Value |
|---|---|
| BAMs | 960 |
| Donor panels | 15 |
| Samples per panel | 64 (`Sq52`–`Sq115`) |
| BAM bytes | ~309 GiB |
| GC indexes | 16 gcrank indexes, format 0.1.0 |
| Single-sample runs | 1,414 |
| Cohort runs | 17 |
| Truth source | Cytogenetic/FISH records for the `Sq52`–`Sq71` lines |

The 15 donor directories are competitive remappings of the same reads, not 15
independent biological replicates. They test reference specificity, not
independent sampling.

## Primary single-sample results

Primary run: *Thinopyrum intermedium* donor with components `J`, `St`, `V`,
default profile (breadth, paired log-ratio, max donor aggregation, 1,000
windows, MAPQ 20, FDR 0.01).

| Event class | Expected | Matched | Correct scope |
|---|---:|---:|---:|
| Core disomic | 11 | 11 | 11 |
| Weak/complex | 6 | 5 | 1 |
| Pending | 1 | 1 | 1 |
| Negative checks | 2 | 0 violations | — |
| Legacy `Sq74`–`Sq76` | 6 | 6 | 4 |

The one weak miss was the `Sq71` V component, which the group-level `max`
aggregation assigned to J. The component-evidence table makes this visible.
Low-coverage and combined profiles recovered it.

## Cohort results

| Cohort | Samples | Expected events | After calibration fix |
|---|---:|---:|---:|
| C2 | 2 | 1 | 1/1 |
| C4 | 4 | 3 | 2/3 |
| C8 | 8 | 7 | 3/7 |
| C8 + `Sq55` control | 8 | 7 | 7/7 |
| C16 | 16 | 17 | 17/17 |
| C20 | 20 | 18 | 18/18 |
| C64 | 64 | 18 | 17/18 |

The pooled-calibration fix changed C16 from 6/17 to 17/17 and C20 from 6/18 to
18/18. C64 improved from 12/18 to 17/18; one weak event remains missing. Small
cohorts such as C4 and C8 can be unstable without an explicit negative control.
C8 with `Sq55` as a control recovers 7/7.

## Low-coverage profiles

The validation compared low-resolution and donor-only alternatives:

| Profile | Events matched | Mean passing calls/run | Approx. extra calls/run |
|---|---:|---:|---:|
| `donor_only_lowcov` | 12/12 | 1.00 | 0.00 |
| `combined_lowcov` | 12/12 | 1.25 | 0.25 |
| `count_lowcov` | 12/12 | 1.33 | 0.33 |
| `combined` | 12/12 | 1.58 | 0.58 |
| `default` | 11/12 | 1.58 | 0.67 |
| `relaxed` | 11/12 | 2.33 | 1.42 |

The current **Sensitive** and **CNV robust** profiles use the low-resolution
ideas from this comparison. The historical validation also mentions a
`Component panel` profile; that profile is not part of the current dashboard.
The current profiles are Balanced, Sensitive, CNV robust, Complex, and Custom.

## Donor specificity

The full 64-sample × 15-donor sweep recovered all 19 target rows. Background
call burden was not uniform:

| Donor | Mean passing calls/sample | Mean calls ≥ 20 Mb |
|---|---:|---:|
| `tr_dicoccoides` | 18.80 | 8.58 |
| `tr_timopheevi` | 7.17 | 5.52 |
| `ae_tauschii` | 4.48 | 1.58 |
| `ae_longissima` | 3.14 | 1.52 |
| `th_intermedium` (target) | 1.06 | 0.98 |
| `ae_umbellulata` | 1.42 | 0.94 |
| `ae_markgagfii` | 1.19 | 0.86 |
| `ae_comosa` | 1.39 | 0.77 |
| `el_sibiricus` | 0.88 | 0.77 |
| `th_elongatum` | 0.94 | 0.66 |
| `ae_uniaristata` | 1.13 | 0.64 |
| `ag_cristatum` | 1.23 | 0.39 |
| `se_cereale` | 1.39 | 0.39 |
| `ho_bulbosum` | 0.27 | 0.23 |

Across 512 strict-unrelated sample–donor runs, 247 had at least one call ≥ 20
Mb (mean 0.61 such calls). The 48 unlabeled samples may contain real unknown
events, so this is a **background call burden**, not a confirmed false-positive
rate. Wheat-relative donors show clear cross-mapping; cohort recurrence masking
and mappability-quality fields help separate recurrent artifacts from
sample-specific events.

## Performance and scale

The deployment runbook records these working numbers:

- Medium resolution (28,000 windows): one BAM completes in about 20 seconds on
  one core. Peak memory is dominated by R, htslib, and the gcrank mappings.
- High resolution (280,000 windows): about ten times the window table. The
  per-window measurements are bounded by one bitset per sample and window.
- The production container is sized at 16 GB memory and 4 CPUs for the
  high-resolution budget.

Upload performance was measured separately:

| Upload path | 1 GiB synthetic upload |
|---|---:|
| Stock httpuv 1.6.17 | 22.3 s (~48 MB/s) |
| Patched httpuv with 1 MiB body coalescing | 9.1 s (~118 MB/s) |

A real 814 MB BAM uploaded through the dashboard in 6.7 s, and the staged file
matched the source MD5. The production image rebuilds httpuv from source with
the patch in `deployment/patches/`.

## Determinism and tests

- Three independent `Sq58` runs produced identical call tables.
- The full test suite at validation time: 1,951 passed, 0 failed, 10 skipped
  (real-data-gated tests).
- `R CMD check --no-manual` on the built tarball with vignettes: **OK**.
- Edge cases: 16/16 passed, including BAI-only warning, duplicate samples,
  missing `SM`, unsorted BAM, wrong assembly, `max_bams`, `max_total_bytes`,
  two read groups with one sample, header-only BAM, stale/corrupt CSI rebuild,
  and read-only-directory staging.
- Upload staging, dashboard startup, and HTTP were exercised; the browser
  upload path was covered by the upload benchmark above.

## Limitations

- FISH truth is chromosome-level and sparse: 11 core events, 6 weak events, 2
  negative checks, and 3 legacy positives.
- The 48 unlabeled samples cannot be treated as negatives.
- The 15 donor panels are remappings, not independent biological replicates.
- Low coverage limits small-segment and half-dose detection.
- No orthogonal molecular truth, breakpoint-level data, absolute copy-number
  standards, or homolog-specific data are available.
- The full 960-BAM sweep was not rerun after the final class-status-only
  change. Target recall and `pass` are unaffected, but stored `class_status`
  labels predate that change.
- The dashboard smoke test covered server startup and HTTP, not a fully
  automated browser upload.

## Reproducibility artifacts

The repository keeps the validation plan, truth tables, run specifications,
results, and report under `test_data/introgression-study/`. The BAM and gcrank
data trees are local and may be gitignored. The report lists the exact
reproducibility paths and the isolated validation library used.

For run-level provenance in a normal analysis, see
[Export Bundle](Export-Bundle) and [Programmatic Use](Programmatic-Use).

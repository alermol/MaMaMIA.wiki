# Export Bundle

The Export tab produces a `mamamia-results.zip` for every run.
Every archive has the same layout: one folder per sample at the root plus
run-wide results alongside them. A single-sample run has one sample folder; a
multi-sample run has one folder per sample.

The bundle is the complete record of a run. It contains every call, the
calibration, the QC tables, the tracks, the karyotype images, the parameter
record, and a self-contained HTML report.

## Download controls

| Control | Scope | Contents |
|---|---|---|
| Download results bundle (.zip) | Whole run | Full bundle described below |
| Download all BEDPE | Current sample | Every call in the selected sample, no other files |
| Download selected BEDPE | Current visible selection | Only the rows selected in the Calls table |
| Download all samples (BEDPE) | Whole cohort | Passing calls from every sample with a `sample` column |

The bundle is built from the full call set. The active view filters affect only
`karyotype-current.svg`; the full, confident, and actual-view SVGs are built
independently. Every sample in the run is exported, including samples other than
the one selected
above the tabs.

The selected BEDPE export uses the rows selected in the rendered Calls table.
If **Passing only** is off, non-passing rows can be selected. Unplaced calls
appear in the table only when **Hide unplaced** is off.

Repeated downloads with unchanged sample, mode, filters, and hide switches
reuse the session's cached ZIP. The archive keeps the timestamp from its first
generation; change a view setting to build a new archive.

## ZIP layout

```text
mamamia-results/
├── README.txt
├── report.html
├── cohort-summary.csv
├── calls-all.csv
├── calls-passing.csv
├── calls-confident.csv
├── calls-summary.csv
├── calls-by-status.csv
├── calls-by-copy-state.csv
├── calls-all.bedpe
├── calls-passing.bedpe
├── calls-confident.bedpe
├── manifest.json
├── checksums.md5
├── qc/
│   ├── calibration.csv
│   ├── masks-summary.csv
│   ├── masks-windows.csv.gz
│   └── plots/
│       ├── calls-by-class.png
│       ├── cohort-calls.png
│       └── masked-fraction-by-group.png
├── tracks/
│   └── masks.bed
├── run/
│   ├── provenance.json
│   ├── config.yml
│   ├── parameters.csv
│   ├── profile-parameters.csv
│   ├── versions.csv
│   ├── session-info.txt
│   ├── assembly.csv
│   ├── reference-indexes.csv
│   ├── samples.csv
│   └── bams.csv
├── <sample-1>/
│   ├── README.txt
│   ├── report.html
│   ├── calls-full.csv
│   ├── calls-passing.csv
│   ├── calls-confident.csv
│   ├── calls-review.csv
│   ├── calls-summary.csv
│   ├── calls-by-group.csv
│   ├── calls-by-status.csv
│   ├── calls-by-copy-state.csv
│   ├── assignment-alternatives.csv
│   ├── calls-all.bedpe
│   ├── calls-passing.bedpe
│   ├── calls-confident.bedpe
│   ├── karyotype-current.svg
│   ├── karyotype-full.svg
│   ├── karyotype-confident.svg
│   ├── karyotype-actual.svg
│   ├── qc/
│   │   ├── metrics-summary.csv
│   │   ├── contig-summary.csv
│   │   ├── scores-summary.csv
│   │   ├── metrics-windows.csv.gz
│   │   ├── scores-windows.csv.gz
│   │   ├── component-evidence.csv
│   │   └── plots/
│   │       ├── coverage-by-group.png
│   │       ├── score-by-group.png
│   │       ├── score-profile.png
│   │       ├── depth-residuals.png
│   │       └── calls-by-class.png
│   └── tracks/
│       ├── calls-recipient.bed
│       ├── calls-donor.bed
│       └── breadth.bedGraph.gz
└── <sample-2>/
    └── ...
```

The exact plot set can depend on the data; `README.txt` is generated from the
files actually written. `cohort-calls.png` is present when the run has more
than one sample.

Sample folders use a filesystem-safe form of the BAM `@RG SM` name. Characters
outside `A-Z`, `a-z`, `0-9`, `.`, `_` and `-` become `-`. A name that collides
with another sample, or with a top-level entry such as `run/`, `qc/` or
`report.html`, gets a numeric suffix (`-2`, `-3`, ...).

### What lives where

| Location | Scope |
|---|---|
| `cohort-summary.csv`, `calls-*.csv`, `calls-*.bedpe`, `report.html` | Whole run |
| `<sample>/calls-*.csv`, BEDPE, karyotypes, tracks, `qc/` | One sample |
| `run/` | Whole run; written once |
| `qc/calibration.csv`, `qc/masks-*`, `qc/plots/*` | Whole run; written once |
| `tracks/masks.bed` | Whole run; written once |

The per-sample folder deliberately does not repeat `run/`, the calibration
table, or the mask tables. Those are run-wide and live at the top level.

## Run-wide files

| File | Contents |
|---|---|
| `cohort-summary.csv` | One row per sample: reads, windows, calls, pass rate, mask burden, and call-class counts. |
| `calls-all.csv` | Every call from every sample, with `sample_name`. |
| `calls-passing.csv` | Passing calls from every sample. |
| `calls-confident.csv` | Passing confident calls from every sample. |
| `calls-summary.csv` | Calls, passing, confident, width, and score by class across the run. |
| `calls-by-status.csv` | Calls by review status across the run. |
| `calls-by-copy-state.csv` | Calls by copy-number state across the run. |
| `calls-all.bedpe` | Every call from every sample as BEDPE, with `sample_name`. |
| `calls-passing.bedpe` | Passing calls from every sample. |
| `calls-confident.bedpe` | Confident calls from every sample. |
| `report.html` | Self-contained run report, including links to each sample report. |

## Per-sample files

| File | Contents |
|---|---|
| `calls-full.csv` | Every call for the sample, all columns, descriptive names. |
| `calls-passing.csv` | `pass == TRUE` for the sample. |
| `calls-confident.csv` | Passing + `class_status == confident` for the sample. |
| `calls-review.csv` | Every call outside the sample's confident set. |
| `calls-summary.csv` | One row per class for the sample. |
| `calls-by-group.csv` | One row per group for the sample. |
| `calls-by-status.csv` | One row per status for the sample. |
| `calls-by-copy-state.csv` | One row per copy-number state for the sample. |
| `assignment-alternatives.csv` | Next-best recipient candidates for the sample. |
| `calls-all.bedpe` | Every sample call in BEDPE format. |
| `calls-passing.bedpe` | Passing sample calls. |
| `calls-confident.bedpe` | Confident sample calls. |
| `qc/metrics-summary.csv` | Coverage, GC, and MAPQ by group and role for the sample. |
| `qc/contig-summary.csv` | Per-contig coverage and GC for the sample. |
| `qc/scores-summary.csv` | Score and residual summaries by group for the sample. |
| `qc/metrics-windows.csv.gz` | Every window metric for the sample. |
| `qc/scores-windows.csv.gz` | Every window score for the sample. |
| `qc/component-evidence.csv` | Per-call evidence for every donor component in the sample. |
| `tracks/calls-recipient.bed` | Sample calls on assigned recipient contigs. |
| `tracks/calls-donor.bed` | Sample calls on donor contigs. |
| `tracks/breadth.bedGraph.gz` | Window breadth for the sample. |

Column descriptions are in [Call Fields](Call-Fields). Each sample folder's
`README.txt` repeats the full dictionary and marks whether each field appears
in CSV and BEDPE.

## Karyotype images

| File | Contents |
|---|---|
| `karyotype-current.svg` | The sample after the active filters and group dimming. For samples other than the selected one, the default passing-call view is used. |
| `karyotype-full.svg` | Every renderable call for the sample, ignoring display filters. |
| `karyotype-confident.svg` | Passing confident calls only. |
| `karyotype-actual.svg` | Confident calls with deleted chromosomes and deletion segments removed. |

The SVGs are static versions of the interactive widget. They use the same
chromosomes, calls, palette, and class colors. See [Karyotype](Karyotype).

## Diagnostics

| File | Contents |
|---|---|
| `cohort-summary.csv` | One row per sample in the run (top level). |
| `qc/metrics-summary.csv` | Coverage, GC, and MAPQ by group and role (sample folder). |
| `qc/contig-summary.csv` | Per-contig coverage and GC (sample folder). |
| `qc/scores-summary.csv` | Score and residual summaries by group (sample folder). |
| `qc/metrics-windows.csv.gz` | Every window metric for the sample: one row per window and role. |
| `qc/scores-windows.csv.gz` | Every window score for the sample. |
| `qc/masks-summary.csv` | Masked windows by group (run-wide, top level). |
| `qc/masks-windows.csv.gz` | Every mask decision, including unmasked windows (run-wide, top level). |
| `qc/calibration.csv` | Thresholds by mode and length bin (run-wide, top level). |
| `qc/component-evidence.csv` | Per-call evidence for every donor component (sample folder). |
| `qc/plots/*.png` | Diagnostic figures generated from the raw tables. |

The compressed CSV files keep a header and descriptive column names. They are
the right place to check a suspicious call, a mask, or a calibration threshold.

## Genome-browser tracks

| File | Contents |
|---|---|
| `tracks/calls-recipient.bed` | Calls on assigned recipient contigs (sample folder). |
| `tracks/calls-donor.bed` | Calls on donor contigs (sample folder). |
| `tracks/masks.bed` | Masked windows in group coordinates (top level). |
| `tracks/breadth.bedGraph.gz` | Window breadth for the sample (sample folder). |

BED and BEDPE intervals are zero-based and half-open. BED scores are zero; the
call class and review status are carried in the name column. `masks.bed` uses
synthetic contig names `group_<group>` because masks are computed in
homology-group coordinates.

## Run records

| File | Contents |
|---|---|
| `run/provenance.json` | Full provenance: application and dependency versions, htslib, gcrank commit, uvr lock hash, config hash, parameters, profile, mask and calibration versions, timestamps, duration. |
| `run/config.yml` | The resolved registry used for the run. |
| `run/parameters.csv` | Key analysis parameters. |
| `run/profile-parameters.csv` | Every effective profile parameter, its default, and whether it changed. |
| `run/versions.csv` | Software and reference versions. |
| `run/session-info.txt` | R session information. |
| `run/assembly.csv` | Contigs, groups, roles, and components. |
| `run/reference-indexes.csv` | Index paths, sizes, and timestamps. |
| `run/samples.csv` | Sample metadata for every sample. |
| `run/bams.csv` | BAM paths, sizes, timestamps, and target counts. |

`run/provenance.json` and `run/config.yml` together are the fastest way to
reconstruct a run. The BAM itself is not copied into the bundle.

## Report and integrity

- The top-level `report.html` summarizes the run and links to each sample
  report. Each sample folder also has its own `report.html` with its tables,
  calibration, QC plots, and karyotype.
- The top-level `README.txt` explains the layout and conventions. Each sample
  folder has its own README with the full column dictionary.
- `manifest.json` lists every payload file with its size and MD5 checksum.
- `checksums.md5` repeats the MD5 sums and also covers the manifest.

The ZIP itself is created atomically: a temporary archive is written first,
then moved into place. If the `7z` command is unavailable, the dashboard reports
a bundle error instead of leaving a partial archive.

## Cohort BEDPE export

A multi-sample BAM also adds **Download all samples (BEDPE)**. It is separate
from the ZIP:

- contains passing calls from every sample;
- adds a `sample` column;
- is written as `mamamia-cohort-introgressions.bedpe`.

The results ZIP is the complete record. The flat cohort BEDPE is a convenience
for genome-browser or downstream analysis when only passing calls are needed.

## Reading a bundle

1. Open the top-level `report.html` for the run overview and sample links.
2. Use `cohort-summary.csv` to compare samples.
3. Use `calls-all.csv` or `calls-passing.csv` for cross-sample tables; both
   carry `sample_name`.
4. Open `<sample>/report.html` for one sample's karyotype and QC.
5. Use `<sample>/calls-full.csv`, `<sample>/qc/`, and `<sample>/tracks/` for
   sample-specific checks.
6. Check the top-level `qc/calibration.csv` and `qc/masks-windows.csv.gz` for
   calibration and masking.
7. Use `<sample>/tracks/*.bed` and `*.bedGraph.gz` in a genome browser, and
   `tracks/masks.bed` for run-wide masks.
8. Use `run/provenance.json` and `run/profile-parameters.csv` to reproduce the
   run.

See [Results and Calls](Results-and-Calls) for interpretation.

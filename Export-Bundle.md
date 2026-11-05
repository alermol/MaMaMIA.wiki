# Export Bundle

The Export tab produces a reproducible ZIP of the current run. The layout
depends on the input:

- **Single-sample BAM** — one bundle for the sample, named
  `mamamia-<sample>-results.zip`.
- **Multi-sample BAM** — one cohort bundle, named
  `mamamia-cohort-results.zip`, with a folder per sample and cohort summaries
  at the top level.

The bundle is the authoritative record of a run. It contains every call, the
calibration, the QC tables, the tracks, the karyotype images, the parameter
record, and a self-contained HTML report.

## Download controls

| Control | Scope | Contents |
|---|---|---|
| Download results bundle (.zip) | Single sample or whole cohort | Full bundle described below |
| Download all BEDPE | Current sample | Every call in the selected sample, no other files |
| Download selected BEDPE | Current visible selection | Only the rows selected in the Calls table |
| Download all samples (BEDPE) | Whole cohort | Passing calls from every sample with a `sample` column |

The bundle is built from the full call set. The active view filters affect only
`karyotype-current.svg`; the **Full view** and **confident** SVGs are built
independently. When a run contains several samples, the bundle contains every
sample, not only the one selected above the tabs.

The selected BEDPE export uses the rows selected in the Calls table after the
current filters. If **Passing only** is off, non-passing rows can be selected
and exported.

## Single-sample ZIP layout

```text
mamamia-<sample>-results/
├── calls-full.csv
├── calls-passing.csv
├── calls-confident.csv
├── calls-review.csv
├── calls-summary.csv
├── calls-by-group.csv
├── calls-by-status.csv
├── calls-by-copy-state.csv
├── assignment-alternatives.csv
├── calls-all.bedpe
├── calls-passing.bedpe
├── calls-confident.bedpe
├── karyotype-current.svg
├── karyotype-full.svg
├── karyotype-confident.svg
├── report.html
├── README.txt
├── manifest.json
├── checksums.md5
├── qc/
│   ├── cohort-summary.csv
│   ├── metrics-summary.csv
│   ├── contig-summary.csv
│   ├── scores-summary.csv
│   ├── metrics-windows.csv.gz
│   ├── scores-windows.csv.gz
│   ├── masks-summary.csv
│   ├── masks-windows.csv.gz
│   ├── calibration.csv
│   ├── component-evidence.csv
│   └── plots/
│       ├── coverage-by-group.png
│       ├── score-by-group.png
│       ├── score-profile.png
│       ├── depth-residuals.png
│       ├── masked-fraction-by-group.png
│       ├── calls-by-class.png
│       └── cohort-calls.png
├── tracks/
│   ├── calls-recipient.bed
│   ├── calls-donor.bed
│   ├── masks.bed
│   └── breadth.bedGraph.gz
└── run/
    ├── provenance.json
    ├── config.yml
    ├── parameters.csv
    ├── profile-parameters.csv
    ├── versions.csv
    ├── session-info.txt
    ├── assembly.csv
    ├── reference-indexes.csv
    ├── samples.csv
    └── bams.csv
```

The bundled example produces 54 files. The exact plot set can depend on the
data; `README.txt` is generated from the files actually written.

## Multi-sample ZIP layout

```text
mamamia-cohort-results/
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
└── samples/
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

Sample folders use a filesystem-safe form of the BAM `@RG SM` name. Characters
outside `A-Z`, `a-z`, `0-9`, `.`, `_` and `-` become `-`; names that collide
after sanitising get a numeric suffix (`-2`, `-3`, ...).

### What lives where

| Location | Scope |
|---|---|
| `cohort-summary.csv`, `calls-*.csv`, `calls-*.bedpe`, `report.html` | Whole cohort |
| `samples/<sample>/calls-*.csv`, BEDPE, karyotypes, tracks, `qc/` | One sample |
| `run/` | Whole run; written once |
| `qc/calibration.csv`, `qc/masks-*`, `qc/plots/*` | Whole run; written once |
| `tracks/masks.bed` | Whole run; written once |

The per-sample folder deliberately does not repeat `run/`, the calibration
table, or the mask tables. Those are run-wide and live at the top level.

## Cohort-level files

| File | Contents |
|---|---|
| `cohort-summary.csv` | One row per sample: reads, windows, calls, pass rate, mask burden, and call-class counts. |
| `calls-all.csv` | Every call from every sample, with `sample_name`. |
| `calls-passing.csv` | Passing calls from every sample. |
| `calls-confident.csv` | Passing confident calls from every sample. |
| `calls-summary.csv` | Calls, passing, confident, width, and score by class across the cohort. |
| `calls-by-status.csv` | Calls by review status across the cohort. |
| `calls-by-copy-state.csv` | Calls by copy-number state across the cohort. |
| `calls-all.bedpe` | Every call from every sample as BEDPE, with `sample_name`. |
| `calls-passing.bedpe` | Passing calls from every sample. |
| `calls-confident.bedpe` | Confident calls from every sample. |
| `report.html` | Self-contained cohort report, including links to each sample report. |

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
| `karyotype-current.svg` | The sample after the active filters and group dimming. For non-selected samples in a cohort bundle, the default passing-call view is used. |
| `karyotype-full.svg` | Every call for the sample, ignoring filters. |
| `karyotype-confident.svg` | Passing confident calls only. |

The SVGs are static versions of the interactive widget. They use the same
chromosomes, calls, palette, and class colors. See [Karyotype](Karyotype).

## Diagnostics

| File | Contents |
|---|---|
| `qc/cohort-summary.csv` | Single-sample bundle only: one row per sample in the run. |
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

## Run and reproducibility

| File | Contents |
|---|---|
| `run/provenance.json` | Full provenance: package and dependency versions, htslib, gcrank commit, uvr lock hash, config hash, parameters, profile, mask and calibration versions, timestamps, duration. |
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

- `report.html` is self-contained. In a single-sample bundle it summarizes the
  run, tables, calibration, QC plots, and the full karyotype. In a cohort
  bundle it summarizes every sample and links to each sample report.
- `README.txt` explains the files and conventions. In a cohort bundle the
  top-level README describes the layout and each sample folder has its own
  README with the full column dictionary.
- `manifest.json` lists every payload file with its size and MD5 checksum.
- `checksums.md5` repeats the MD5 sums and also covers the manifest.

The ZIP itself is created atomically: a temporary archive is written first,
then moved into place. If the `zip` command is unavailable, the dashboard
reports a bundle error instead of leaving a partial archive.

## Cohort BEDPE export

A multi-sample BAM also adds **Download all samples (BEDPE)**. It is separate
from the ZIP:

- contains passing calls from every sample;
- adds a `sample` column;
- is written as `mamamia-cohort-introgressions.bedpe`.

The cohort ZIP is the complete record. The flat cohort BEDPE is a convenience
for genome-browser or downstream analysis when only passing calls are needed.

## Reading a bundle

For a single-sample bundle:

1. Open `report.html` for the summary and the karyotype.
2. Use `calls-full.csv` for the complete table; filter on
   `passes_calibration` and `review_status`.
3. Use `calls-confident.csv` for the conservative set.
4. Check `qc/calibration.csv` and `qc/scores-windows.csv.gz` if a call seems
   surprising.
5. Check `qc/masks-windows.csv.gz` and `qc/component-evidence.csv` for masking
   and component effects.
6. Use `tracks/*.bed` and `*.bedGraph.gz` in a genome browser.
7. Use `run/provenance.json` and `run/profile-parameters.csv` to reproduce the
   run.

For a cohort bundle:

1. Open the top-level `report.html` for the cohort overview and sample links.
2. Use `cohort-summary.csv` to compare samples.
3. Use `calls-all.csv` or `calls-passing.csv` for cross-sample tables; both
   carry `sample_name`.
4. Open `samples/<sample>/report.html` for one sample's karyotype and QC.
5. Use the sample folder's `calls-full.csv`, `qc/`, and `tracks/` for
   sample-specific checks.
6. Use `run/provenance.json` and `run/config.yml` to reproduce the run.

See [Results and Calls](Results-and-Calls) for interpretation and
[Programmatic Use](Programmatic-Use) for the API that can write BEDPE files
directly.

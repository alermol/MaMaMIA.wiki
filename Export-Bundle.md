# Export Bundle

The Export tab produces a reproducible ZIP for the current sample. The bundle
is the authoritative record of a run: it contains every call, the calibration,
the QC tables, the tracks, the karyotype images, the parameter record, and a
self-contained HTML report.

## Download controls

| Control | Scope | Contents |
|---|---|---|
| Download results bundle (.zip) | Current sample | Full bundle described below |
| Download all BEDPE | Current sample | Every call, no other files |
| Download selected BEDPE | Current visible selection | Only the rows selected in the Calls table |
| Download all samples (BEDPE) | Whole cohort | Passing calls from every sample with a `sample` column |

The bundle is always built from the full call set for the selected sample. The
active view filters affect only `karyotype-current.svg`. The **Full view** and
**confident** SVGs are built independently.

The selected BEDPE export uses the rows selected in the Calls table after the
current filters. If **Passing only** is off, non-passing rows can be selected
and exported.

## ZIP layout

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

## Primary results

| File | Rows | Notes |
|---|---|---|
| `calls-full.csv` | Every call | All columns, descriptive names. |
| `calls-passing.csv` | `pass == TRUE` | Calibrated calls. |
| `calls-confident.csv` | Passing + `class_status == confident` | The confident set. |
| `calls-review.csv` | Every call outside the confident set | Includes non-passing, ambiguous, and needs-review calls. |
| `calls-summary.csv` | One row per class | Calls, passing, confident, width, and score summaries. |
| `calls-by-group.csv` | One row per group | Calls and masked fraction. |
| `calls-by-status.csv` | One row per status | Confident, ambiguous, needs-review counts. |
| `calls-by-copy-state.csv` | One row per state | Balanced, gain, loss, compound, neutral counts. |
| `assignment-alternatives.csv` | One row per call with alternatives | Next-best recipient candidates. |
| `calls-all.bedpe` | Every call | BEDPE, descriptive names. |
| `calls-passing.bedpe` | Passing calls | `passes_calibration = TRUE`. |
| `calls-confident.bedpe` | Confident calls | Passing + confident. |

Column descriptions are in [Call Fields](Call-Fields). `README.txt` repeats the
full dictionary and marks whether each field appears in CSV and BEDPE.

## Karyotype images

| File | Contents |
|---|---|
| `karyotype-current.svg` | The current sample after the active filters and group dimming. |
| `karyotype-full.svg` | Every call for the sample, ignoring filters. |
| `karyotype-confident.svg` | Passing confident calls only. |

The SVGs are static versions of the interactive widget. They use the same
chromosomes, calls, palette, and class colors. See [Karyotype](Karyotype).

## Diagnostics

| File | Contents |
|---|---|
| `qc/cohort-summary.csv` | One row per sample in the run. |
| `qc/metrics-summary.csv` | Coverage, GC, and MAPQ by group and role. |
| `qc/contig-summary.csv` | Per-contig coverage and GC. |
| `qc/scores-summary.csv` | Score and residual summaries by group. |
| `qc/metrics-windows.csv.gz` | Every window metric for the sample: one row per sample, window, and role. |
| `qc/scores-windows.csv.gz` | Every window score: one row per sample and group window. |
| `qc/masks-summary.csv` | Masked windows by group. |
| `qc/masks-windows.csv.gz` | Every mask decision, including unmasked windows. |
| `qc/calibration.csv` | Thresholds by mode and length bin. |
| `qc/component-evidence.csv` | Per-call evidence for every donor component. |
| `qc/plots/*.png` | Diagnostic figures generated from the raw tables. |

The compressed CSV files keep a header and descriptive column names. They are
the right place to check a suspicious call, a mask, or a calibration threshold.

## Genome-browser tracks

| File | Contents |
|---|---|
| `tracks/calls-recipient.bed` | Calls on assigned recipient contigs. |
| `tracks/calls-donor.bed` | Calls on donor contigs. |
| `tracks/masks.bed` | Masked windows in group coordinates. |
| `tracks/breadth.bedGraph.gz` | Window breadth for the sample. |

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
| `run/samples.csv` | Sample metadata. |
| `run/bams.csv` | BAM paths, sizes, timestamps, and target counts. |

`run/provenance.json` and `run/config.yml` together are the fastest way to
reconstruct a run. The BAM itself is not copied into the bundle.

## Report and integrity

- `report.html` is self-contained. It summarizes the run, tables, calibration,
  QC plots, and the full karyotype. It is designed to be opened without the
  bundle directory.
- `README.txt` explains the files, conventions, and column dictionary.
- `manifest.json` lists every payload file with its size and MD5 checksum.
- `checksums.md5` repeats the MD5 sums and also covers the manifest.

The ZIP itself is created atomically: a temporary archive is written first,
then moved into place. If the `zip` command is unavailable, the dashboard
reports a bundle error instead of leaving a partial archive.

## Cohort export

A multi-sample BAM adds **Download all samples (BEDPE)** to the Export tab. It:

- contains passing calls from every sample;
- adds a `sample` column;
- is written as `mamamia-cohort-introgressions.bedpe`;
- is separate from the per-sample bundle.

The per-sample bundle still exports only the sample selected above the tabs.
Download each sample separately if you need per-sample bundles.

## Reading a bundle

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

See [Results and Calls](Results-and-Calls) for interpretation and
[Programmatic Use](Programmatic-Use) for the API that can write BEDPE files
directly.

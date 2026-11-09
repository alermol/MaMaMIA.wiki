# Development

This page describes the repository layout, module boundaries, tests, fixtures,
and release checks for MaMaMIA 0.1.0.

## Requirements

- R 4.6.1 (`.r-version` and `uvr.toml`).
- A C++23 compiler; the Docker image uses GCC 14 on Debian trixie.
- `Rhtslib` for htslib.
- `uvr` for the pinned R and dependency set.
- Node.js only for the JavaScript syntax check.
- Docker for the production image and smoke test.

## Repository layout

| Path | Contents |
|---|---|
| `app.R` | Shiny entrypoint; loads the source application and starts the UI. |
| `R/` | Application modules plus the source loader (`R/load.R`). |
| `src/` | C++ htslib and gcrank wrappers, plus vendored gcrank. |
| `config/assemblies.example.yml` | Production registry example. |
| `data/bam-demo/` | Synthetic BAM, registry, and gcrank index for the demo. |
| `data/example/` | Pre-computed example result and registry. |
| `www/htmlwidgets/` | Karyotype htmlwidget JavaScript and CSS. |
| `www/` | Logo, font, and font CSS. |
| `tests/testthat/` | Unit, integration, dashboard, and export tests. |
| `tools/` | Native build, registry validation, gcrank build, and fixture generators. |
| `deployment/` | Dockerfile, ShinyProxy spec, entrypoint, smoke test, patches. |
| `test_data/` | Local real-data validation tree; large data may be gitignored. |

## Module map

| Module | Responsibility |
|---|---|
| `R/app-bam.R` | Launcher, state, upload, staging, preflight UI, sidebar, run orchestration. |
| `R/app-theme.R` | Dashboard theme, CSS, fonts, favicon, asset URLs. |
| `R/cohort-export.R` | Cohort summary table and cohort BEDPE export. |
| `R/dashboard.R` | Explorer module: filters, calls table, karyotype export payloads, downloads, `exploreIntrogressions()`. |
| `R/analysis-context.R` | Registry plus species pair resolved into one runnable analysis context. |
| `R/calibration-parameters.R` | One object for bins, floors, controls, FDR and segmentation defaults. |
| `R/bundle-cache.R` | Per-session result-bundle cache. |
| `R/bundle-request.R` | Bundle input identity and structured cache key. |
| `R/bundle-schema.R` | Required and optional bundle QC columns and pre-write validation. |
| `R/call-schema.R` | Canonical call record fields, labels and export aliases. |
| `R/call-status.R` | Shared component, mappability and status rules. |
| `R/call-tooltip.R` | Resolved per-call tooltip model. |
| `R/explorer-filter.R` | Pure explorer filtering, display groups and rendered-call projection. |
| `R/karyotype.R` | Karyotype payload, call attachment, htmlwidget bindings. |
| `R/karyotype-scene.R` | Shared display policy for browser and static SVG. |
| `R/config.R` | Version 2 registry parsing, path resolution, validation, species/assembly resolution. |
| `R/preflight.R` | BAM preflight table, limits, sample/size checks. |
| `R/bam-header.R` | Header parsing, sort order, `@RG` samples, error conditions. |
| `R/bam-index.R` | CSI validation and atomic index build, BAM staging. |
| `R/assembly-match.R` | Exact BAM-header-to-assembly matching. |
| `R/windows.R` | `contigs.tsv`, group-aware exact-N windows. |
| `R/gcrank.R` | gcrank index handles, contig metadata, GC queries, LRU cache. |
| `R/counts.R` | Read counting over `GRanges`. |
| `R/window-metrics.R` | Count/breadth metrics and lambda derivation. |
| `R/scoring.R` | Paired log-ratio, component aggregation, GC correction, median polish. |
| `R/masks.R` | Cohort recurrence mask. |
| `R/segmentation.R` | CBS and gap merging. |
| `R/calibration.R` | Length-stratified empirical thresholds. |
| `R/calls.R` | Class, evidence, confidence, copy state, QC status. |
| `R/assignment.R` | All-vs-all recipient placement. |
| `R/assignment-calibration.R` | Recipient residuals, null thresholds, interval schedule. |
| `R/component-evidence.R` | Per-call, per-component evidence. |
| `R/export-bundle.R` | Bundle writer, column dictionary, BEDPE writer, static karyotype SVG. |
| `R/export-bundle-cohort.R` | Cohort ZIP orchestration. |
| `R/export-bundle-diagnostics.R` | QC tables, tracks, run files, manifest, checksums, HTML report. |
| `R/export-bundle-plots.R` | Diagnostic PNG plots. |
| `R/bedpe.R` | BEDPE table and `writeCallsToBedpe()`. |
| `R/profiles.R` | Named profile contracts. |
| `R/example-data.R` | Bundled example loading, sanitising and progress replay. |
| `R/pipeline-bam.R` | `analyzeBamInput()` orchestration and provenance. |
| `R/validation.R` | `BamAnalysisResult` contract. |
| `R/utils.R` | Shared helpers. |
| `src/htslib-utils.cpp` | htslib counting/indexing. |
| `src/gcrank-wrapper.cpp` | gcrank handle and query bridge. |

## Data flow

```text
app-bam.R
  state/config -> preflight -> staged BAM -> analyzeBamInput()
                                              |
                                              v
                                    BamAnalysisResult
                                              |
                         +--------------------+--------------------+
                         |                                         |
                    dashboard.R                             export-bundle.R
                    filters, calls table,                   CSV, BEDPE, SVG,
                    karyotype, downloads                    QC, report, ZIP
                         │
                         ▼
                    bundle-request.R
                    bundle-cache.R
                         │
                         ▼
                    cached ZIP or new archive
```

The app is intentionally thin. Measurement, scoring, masking, segmentation,
calibration, classification, and placement live in pipeline modules and are
covered by tests independently of Shiny.

## Setup

```sh
uvr sync --frozen
uvr activate --write-shim
. .uvr/activate
Rscript tools/build-native.R
```

`tools/build-native.R` substitutes the Rhtslib flags into `src/Makevars` and
compiles `lib/MaMaMIA.so`. The application is loaded from source; there is no
separate installation step.

## Tests

Run the test suite from the source tree:

```sh
Rscript tests/run-tests.R
```

The runner loads the source application, rebuilds the native library when it is
missing, and executes `tests/testthat/`. Pass a regular expression to run a
subset, for example `Rscript tests/run-tests.R dashboard`.

The suite covers:

- config validation and species/assembly resolution;
- BAM headers, sample resolution, CSI validation and staging;
- exact-N windows and GC extraction;
- counts, breadth, scoring, masks, CBS, calibration, classification;
- recipient assignment;
- karyotype payload and static SVG behavior;
- profiles and provenance;
- export bundle contents, checksums, column inventory, and bundle caching;
- the dashboard, uploads, filters, and downloads;
- integration and real-data-gated tests.

JavaScript syntax check:

```sh
node --check www/htmlwidgets/mamamiaKaryotypeCard.js
```

Registry validation:

```sh
Rscript tools/validate-config.R config/assemblies.example.yml
```

Image smoke test:

```sh
docker build -f deployment/Dockerfile -t mamamia:0.1.0 .
docker run --rm mamamia:0.1.0 uvr run /app/deployment/smoke-test.R
```

The smoke test renders a cairo text probe before the pipeline and a real score
profile at the end, so a missing fontconfig setup fails before the dashboard.

## Fixtures

| Fixture | Use |
|---|---|
| `data/bam-demo/` | 20 kb synthetic contigs, 100-window demo, toy calibration. |
| `data/example/` | Pre-computed example result for the **Example data** button. |
| `test_data/ui-fixture/tiny-upload.bam` | 2 KB upload/preflight fixture. |
| `test_data/ui-fixture/ui-multi.bam` | Multi-sample cohort fixture. |
| `test_data/bam_files/` | Local real-data BAM panels. |
| `test_data/gcidx/` | Local gcrank indexes for the real panels. |
| `test_data/introgression-study/` | Validation plan, truth tables, results, report. |

Large fixtures are local and may be gitignored. Tests that need them should
skip cleanly when they are absent.

## Adding a profile

1. Add a contract in `mamamia_analysis_profiles()` with `label`,
   `short_description`, `description`, and `parameters`.
2. Set only parameters that differ from Balanced.
3. Ensure the profile resolution is allowed by the target registries, or make
   the dashboard report the incompatibility clearly.
4. Add tests for the contract and the profile selector.
5. Document the profile in [Analysis Profiles](Analysis-Profiles) and update
   the README/wiki links if the profile set changes.

The dashboard treats any Advanced edit as Custom; the profile remains the
template and the provenance records both `profile` and `profile_base`.

## Adding a registry field

1. Add the key to the relevant validator in `R/config.R`.
2. Add the default in `.config_defaults()` or `.config_server_defaults()`.
3. Normalize paths relative to the YAML file.
4. Add a positive test and a rejection test.
5. Document the field in [Configuration Reference](Configuration-Reference).

Unknown keys are rejected by design; a new field must be added to the supported
list and to the documentation in the same change.

## Adding a dashboard field

1. Add the column to the call table (or the relevant QC table).
2. Add a label and description in `bam_call_column_labels()` and
   `bam_bundle_column_dictionary()`.
3. Add it to the brief columns only if it belongs in the default view.
4. Add it to the bundle README and, when relevant, the report.
5. Add a test for the column inventory.
6. Update [Call Fields](Call-Fields).

The export bundle's `manifest.json` and `checksums.md5` must match the files
actually written; tests assert the inventory.

## Release checklist

1. Update `VERSION` and `.MaMaMIAPipelineVersion` together.
2. Update README and wiki links if the interface or deployment changed.
3. Run `Rscript tests/run-tests.R`.
4. Run the image build and smoke test.
5. Validate the production registry and its indexes.
6. Refresh UI screenshots if the interface changed.
7. Tag the release and publish the image.

The wiki is a separate Git repository (`MaMaMIA.wiki`). Keep it in sync with
the application sources; it is not part of the image.

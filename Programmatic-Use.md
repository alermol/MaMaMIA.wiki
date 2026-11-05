# Programmatic Use

The dashboard is the primary interface, but the package also exposes the
registry, preflight, pipeline, profiles, BEDPE export, and explorer as R
functions. This page is an API map; the function reference is in `man/`.

The package requires R >= 4.6.0. The dashboard functions additionally need the
Suggests packages `shiny`, `bslib`, `DT`, `htmltools`, `htmlwidgets`,
`shinyWidgets`, and `gridlayout`.

## Quick start with the bundled demo

```r
library(MaMaMIA)

demo <- system.file("extdata", "bam-demo", package = "MaMaMIA")
config <- readMaMaMIAConfig(file.path(demo, "assemblies.yml"))

pair <- resolveSpeciesAssembly(
    config,
    donor = "secale_like",
    recipient = "triticum_like"
)

result <- analyzeBamInput(
    file.path(demo, "demo.bam"),
    pair$config,
    assembly = pair$key,
    windows_per_chromosome = 100L,
    metric = "count",
    calibration = list(
        min_mb = 0.001,
        length_bins_mb = c(0.001, 0.01, Inf),
        floors = c(0.3, 0.3)
    ),
    cores = 1L
)

result$samples[, c("sample", "mode", "n_windows", "n_calls")]
```

The toy calibration matches the demo's 20 kb contigs. Real data uses the
default 5 Mb minimum and production bins.

## Registry and assembly

```r
config <- readMaMaMIAConfig("assemblies.yml")
validateMaMaMIAConfig(config)

listMaMaMIASpecies(config)
listMaMaMIAAssemblies(config)   # empty before a pair is resolved

pair <- resolveSpeciesAssembly(
    config,
    donor = "secale_cereale",
    recipient = "triticum_aestivum",
    recipient_components = c("A", "B", "D"),
    donor_components = "R"
)

pair$key
pair$assembly$pairs
pair$unpaired
```

- `readMaMaMIAConfig()` reads, normalizes, validates, and caches a registry.
- `resolveSpeciesAssembly()` derives an assembly and registers it in the
  returned `config`.
- `recipient_components` and `donor_components` are optional. When omitted, a
  species with a `default_component` uses it; otherwise every component is
  selected. The dashboard always passes every component.
- `donor` and `recipient` must be different species.

## Header, preflight, and indexing

```r
header <- bamHeaderInfo("sample.bam")
header$samples
header$targets
header$sort_order

preflight <- preflightBams("sample.bam", pair$config, assembly = pair$key)
preflight[, c("sample", "assembly", "index_status", "warnings")]

index <- ensureBamIndex("sample.bam", min_shift = 14L, threads = 4L)
```

`preflightBams()` accepts a character vector of BAM paths. The registry's
`server.max_bams` and `server.max_total_bytes` limit the input. The dashboard
uses one file; a programmatic cohort can pass several when the registry allows
it.

## Pipeline primitives

`analyzeBamInput()` is the orchestration function. The stages are also exported
for inspection and testing:

```r
contigs <- readContigsTsv(file.path(demo, "demo.gcrank", "contigs.tsv"))
windows <- makeAnalysisWindows(pair$assembly, contigs, 100L)
header <- bamHeaderInfo(file.path(demo, "demo.bam"))

gc <- data.frame(
    chr_id = windows$table$chr_id,
    start = windows$table$start,
    stop = windows$table$stop,
    gc = gcrankGc(
        file.path(demo, "demo.gcrank"),
        contig = windows$table$chr_id,
        start = windows$table$start,
        end = windows$table$stop
    )
)

measured <- countWindowMetrics(
    file.path(demo, "demo.bam"),
    windows,
    samples = header$samples,
    read_groups = header$read_groups
)
metrics <- buildWindowMetrics(measured, windows, gc)

scores <- scoreIntrogression(
    metrics,
    mode = "single",
    metric = "breadth",
    donor_aggregation = "max"
)

# Single-sample input has no cohort, so this is an all-false mask.
masks <- buildWindowMask(metrics, scores, mode = "single")
calls <- segmentScores(scores, masks)
calibrated <- calibrateSegments(calls)
calls <- classifyCalls(calibrated$calls)
```

The exact calls differ from `analyzeBamInput()` because the orchestration also
runs assignment, class-threshold calibration, and provenance. Use the
orchestrator for production and the primitives for diagnostics.

| Function | Purpose |
|---|---|
| `readContigsTsv()` | Read a gcrank `contigs.tsv`. |
| `gcrankContigs()` | List contigs in an index. |
| `gcrankGc()` | Query GC for half-open intervals. |
| `gcrankClearCache()` | Close cached index handles; use at process shutdown or as an explicit admin action. |
| `makeAnalysisWindows()` | Build exact-N windows. |
| `countReads()` | Count reads in a `GRanges` set. |
| `countWindowMetrics()` | Count and breadth in one htslib pass. |
| `buildWindowMetrics()` | Join metrics and GC, derive lambdas. |
| `scoreIntrogression()` | Paired or donor-only score. |
| `buildWindowMask()` | Cohort recurrence mask; returns an unmasked table for single-sample input. |
| `applyWindowMask()` | Set masked windows to `NA`. |
| `segmentScores()` | CBS and gap merging. |
| `calibrateSegments()` | Length-stratified thresholds. |
| `classifyCalls()` | Class, evidence, confidence, copy state. |
| `analyzeBamInput()` | Full pipeline, assignment, provenance, validation. |
| `validateBamAnalysisResult()` | Check the result contract. |

## Profiles

```r
profiles <- mamamia_analysis_profiles()
names(profiles)
profiles$balanced$parameters

sensitive <- mamamia_analysis_profile("sensitive")
sensitive$parameters
```

`mamamia_analysis_profile(NULL)` and `"custom"` return `NULL`. Unknown profile
names raise `MaMaMIAProfileError`. Profile resolution must be allowed by the
registry's `allowed_windows`.

`analyzeBamInput()` records `profile` and `profile_base` in the provenance.
Pass the same values to reproduce a named run.

## BEDPE export

```r
writeCallsToBedpe(
    result,
    "calls.bedpe",
    samples = "example-sample",
    pass_only = TRUE
)
```

`writeCallsToBedpe()` accepts a `BamAnalysisResult` or a calls data frame with
`windows` supplied. It writes one row per call with donor and recipient
intervals, score, class, class evidence/confidence/status, confidence, method,
mode, pass, and dosage fields. Calls with `recipient_assignment =
"no_recipient_loss"` keep `NA` recipient coordinates.

## Dashboard functions

```r
# BAM-first dashboard: upload, preflight, run, explore
runMaMaMIA(
    config = "assemblies.yml",
    max_request_size = 5 * 1024^3,
    host = "127.0.0.1",
    port = 3838,
    launch.browser = TRUE
)

# Explorer over an existing result
exploreIntrogressions(result, host = "127.0.0.1", port = 3838)
```

`runMaMaMIA()` reads `MAMAMIA_CONFIG` when `config = NULL`. It sets
`options(shiny.maxRequestSize = max_request_size)`. `exploreIntrogressions()`
opens the same karyotype, calls, and export modules over an existing result.

Both require the dashboard Suggests packages. A missing package produces an
install hint rather than a partial app.

## Options and environment

| Setting | Effect |
|---|---|
| `MAMAMIA_CONFIG` | Registry path used by `runMaMaMIA()` when `config = NULL`, and by the ShinyProxy entrypoint. |
| `options(MaMaMIA.cores = n)` | Core budget for the pipeline. `analyzeBamInput(cores = n)` sets it for the call. |
| `options(MaMaMIA.htslib_threads = n)` | htslib decode threads per BAM. The pipeline derives it from the core budget. |
| `options(MaMaMIA.config_cache = FALSE)` | Disable the registry cache. |
| `OMP_NUM_THREADS=1` | Set by the production image for deterministic results. |
| `R_USER_CACHE_DIR` | Writable cache directory in the container. |

## Result contract

A `BamAnalysisResult` has twelve fields:

```text
assembly, config, bams, samples, windows, gc,
metrics, scores, masks, calibration, calls, provenance
```

`validateBamAnalysisResult()` checks the named fields and the required columns
of `metrics`, `scores`, `masks`, `calibration`, and `calls`. See
[Results and Calls](Results-and-Calls) and [Call Fields](Call-Fields).

## Reproducibility

The result provenance records package, R, Rhtslib, GenomicRanges, DNAcopy, and
htslib versions; the gcrank commit; the uvr lock hash; the config hash; the
profile and parameters; mask and calibration versions; BAM metadata; and the
run duration. Use it with `run/config.yml` and `run/profile-parameters.csv`
from the export bundle to reconstruct a run.

For an end-to-end example with real data, see
`vignettes/Overview.Rmd`. For the exact test commands, see
[Development](Development).

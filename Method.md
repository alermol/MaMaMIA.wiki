# Method

MaMaMIA detects interspecific introgression from coverage breadth and read
counts. The method is ploidy-agnostic: donor and recipient may each contribute
any number of components, and homoeologs are compared within chromosome groups.

The implementation is a sequence of explicit tables. Each stage writes a
contract that can be inspected, exported, and tested.

```text
BAM + registry
      |
      v
  preflightBams()        header, samples, assembly match, CSI
      |
      v
 makeAnalysisWindows()   exact-N windows per contig
      |
      v
  extractWindowGc()      gcrank GC per window
      |
      v
 countWindowMetrics()    counts + covered bases in one htslib pass
      |
      v
 buildWindowMetrics()    breadth, lambda_breadth, lambda_count
      |
      v
 scoreIntrogression()    paired donor/recipient log-ratio
      |
      v
 buildWindowMask()       panel / cohort / blacklist / physical
      |
      v
 segmentScores()         CBS + gap merging
      |
      v
 calibrateSegments()     length-stratified empirical threshold
      |
      v
 classifyCalls()         class, evidence, confidence, copy state
      |
      v
 assignCallPositions()   recipient placement + dosage
      |
      v
 BamAnalysisResult
```

## 1. Preflight

`preflightBams()` parses each BAM header once and resolves:

- the format (BAM only);
- `@HD SO:coordinate`;
- target sequences and lengths;
- `@RG ID`/`SM` samples;
- a matching assembly;
- a valid CSI index, creating one atomically when needed.

The sample set is expanded to one row per sample. A multi-sample BAM is one
file but several samples. Duplicate sample names across inputs are rejected.

## 2. Exact-N windows

Every target contig is tiled into exactly `n` contiguous, half-open windows:

```text
start_i = floor((i - 1) * L / n)
stop_i  = floor(i * L / n)
```

`i` is zero-based, `L` is the contig length, and `n` is the requested windows
per chromosome. The last window ends at `L`. A larger `n` gives finer
breakpoints and a larger table.

Windows are stored in assembly order: recipient contigs first, then donor
contigs. Each row carries `chr_id`, `chr_name`, `component`, `group`,
`copy_number`, `role`, `iid`, `start`, `stop`, and `length`.

## 3. GC

`extractWindowGc()` reads the per-window GC from the gcrank index. The index
must use the same contig IDs and lengths as the assembly. Window GC is joined
to the window table by `chr_id`, `start`, and `stop`; a missing window is an
error rather than a silent zero.

## 4. Counts and breadth

`countWindowMetrics()` makes one htslib pass per BAM and returns, per sample
and window:

- `count`: alignments passing MAPQ and the exclude flags;
- `covered`: aligned bases covering the window;
- `mapq_high`: alignments at or above the MAPQ threshold;
- `read_length`: the representative read length.

`buildWindowMetrics()` derives:

```text
breadth        = covered / window_length
lambda_breadth = -log(max(1 - breadth, 1e-12))
lambda_count   = count * read_length / window_length
```

`combined` uses the geometric mean in lambda space:

```text
lambda_combined = sqrt((lambda_breadth + eps) * (lambda_count + eps))
```

with `eps = 1e-4`. Breadth saturates less abruptly than raw counts at high
coverage; count depth adds information when breadth is near 1.

## 5. Scoring

The primary score is the paired donor/recipient log-ratio:

```text
y = log(lambda_donor + eps) - log(lambda_recipient + eps)
```

`score = donor_only` uses:

```text
y = log(lambda_donor + eps)
```

This is the CNV-robust fallback: it ignores the recipient denominator.

### Component aggregation

At each group window:

- recipient components with positive copy number are averaged;
- donor components are combined by `max` (default), `mean`, or `sum`;
- `max` selects the donor component with the strongest donor/recipient
  log-ratio, so one supported component is not diluted by the others.

The score table records `donor_component`, `n_donor`, `n_recipient`,
`donor_component_spread`, `recipient_component_spread`, and
`n_donor_supported`. Large spreads or more than one supported donor component
flag component heterogeneity.

### GC correction

A single sample is corrected with a natural spline:

1. Fit `y ~ ns(gc, df = 3)` on finite windows, using the lower 90% of the
   score distribution so real events do not dominate the fit.
2. Subtract the predicted value.
3. Median-center the residuals.

If there are fewer than 20 finite windows or fewer than 3 unique GC values, the
score is median-centered without a spline.

A cohort uses median polish on a window × sample matrix. This removes the
shared window effect and each sample's library/ploidy offset. The donor,
recipient, and total residuals are corrected the same way.

### Relative donor copies

The score table also reports a relative copy estimate:

```text
lambda_copy  = recipient_mean * n_active_components / sum(copy_number)
donor_copies = donor_mean / lambda_copy
donor_fraction = donor_copies / (donor_copies + sum(copy_number))
```

These are relative to the configured copy number, not absolute measurements.

## 6. Masks

`buildWindowMask()` tries sources in this order:

1. **Panel mask** — a fixed table built from a reference cohort on the same
   window grid. The table has `group`, `iid`, `f`, `posterior`, `mask`, and
   `version`.
2. **Cohort recurrence mask** — in multi-sample mode, the fraction of samples
   with a positive score (`score_raw > 0.5`) per window. Windows above the
   recurrence threshold are masked. In cohorts smaller than 10, the effective
   threshold is raised so a unique event is not masked.
3. **BED blacklist** — intervals in contig coordinates, layered on top of the
   source above.
4. **Physical fallback** — the terminal `physical_fallback_mb` at both ends of
   each contig, capped at 10% of a short contig, used only when no other source
   was selected.

Masked windows are set to `NA` **before** CBS. Segment boundaries and gap
merging still see the full window grid, so a mask does not shift the coordinate
system. `masks$source` and `masks$version` record what was applied.

## 7. Segmentation

`segmentScores()` runs circular binary segmentation (DNAcopy) separately for
each sample × chromosome group:

- `alpha = 0.001`;
- `undo.splits = "sdundo"`, `undo.SD = 1`;
- `min.width = 5` windows.

Adjacent positive segments are merged when:

- the gap is at most 100 windows;
- the mean score in the gap is above `-0.5`;
- the segment mean is above `0.25`.

Merged means are weighted by the number of CBS windows, not by the widened
span. Segments shorter than the minimum call length (5 Mb by default) are
dropped. The call table receives group-level `start_bp`/`end_bp` scaled to the
group length.

## 8. Calibration

Segment scores are calibrated by length. The default bins are:

```text
5-10, 10-25, 25-50, 50-100, >100 Mb
```

For each mode and bin, the threshold is:

```text
threshold = max(floor, empirical 1 - FDR quantile of control segment means)
```

- `FDR = 0.01` by default.
- The floors are the profile's five values.
- With explicit controls, the empirical quantile uses the control segments.
- Without controls, single-sample and cohort modes fit a two-component mixture
  and use the null component so real events do not inflate the threshold.
- Sparse control bins are shrunk toward the mode-wide threshold.

A call passes when `score_mean > threshold`. `threshold` and `pass` are stored
per call, and `result$calibration` holds the table by mode and length bin.

## 9. Classification

Classification uses donor, recipient, and total-depth residuals:

| Condition | Class |
|---|---|
| donor gain + recipient loss | `substitution` |
| donor gain + recipient gain | `complex` |
| donor gain only | `addition` |
| recipient loss only | `deletion` |
| recipient gain only | `other` |
| no side strong | `other` |

A total-depth imbalance turns a two-sided event into `complex`; an inconsistent
combination (donor gain with total loss, or recipient loss with total gain) is
also `complex`. `class_evidence` records the supporting side(s).

Default cutoffs are donor `+0.5`, recipient loss `-0.5`, recipient gain `+0.5`,
and total `±0.5`, with a high-confidence floor at `±1.0`. When controls are
available, the cutoffs are calibrated from their segment distributions.

### Confidence and status

| Field | Meaning |
|---|---|
| `class_confidence` | `high`, `moderate`, or `low` confidence in the class. |
| `class_status` | `confident`, `ambiguous`, or `needs_review` review status. |
| `confidence` | Legacy donor-effect confidence (`high`, `moderate`, `low`). |
| `component_status` | `consistent` or `heterogeneous`. |
| `mappability_status` | `ok` or `low` (high-MAPQ fraction below 0.5). |

`class_status` is derived from `pass` and `class_confidence`:

```text
not passing              -> needs_review
high + passing           -> confident
moderate + passing       -> ambiguous
low + passing            -> needs_review
```

A heterogeneous component status or low mappability downgrades a high
confidence to moderate and a confident status to ambiguous. Compound calls are
always `needs_review`.

## 10. Recipient placement and dosage

Detection stays group-level: a call says that a chromosome group carries
donor-like content. `assignCallPositions()` asks which recipient contig is the
most likely host.

For every call, every recipient contig is scored using:

- the lower confidence bound of recipient depletion inside the call interval;
- a cohort breadth baseline in multi-sample mode, or a same-contig outside
  baseline in single-sample mode;
- a same-group homology bonus;
- a width penalty comparing the donor segment fraction with the recipient
  deletion-run fraction;
- a whole-chromosome mismatch penalty.

A per-sample global assignment chooses at most one call per recipient contig,
with a dummy **no host** option and a second pass for extra non-overlapping
segments. A cross-group choice is reported as a translocation candidate; it is
only marked assigned when the call's own group also has a reliable candidate.

Placement values:

| Value | Meaning |
|---|---|
| `assigned` | A recipient host was chosen. |
| `ambiguous` | A host exists but the margin over the next candidate is small. |
| `cross_group` | The best host is outside the call's chromosome group. |
| `no_recipient_loss` | No recipient deletion anchors the call; shown as `no host`. |

Dosage is relative to the configured copy number:

- `affected_fraction` is the estimated fraction of recipient copies affected;
- `affected_copies` is the rounded count when the estimate is close enough;
- `donor_copies` is the relative donor-copy estimate;
- `dosage_confidence` is `high`, `moderate`, `low`, or `unavailable`.

The tooltip labels these as **estimated** because they are continuous
estimates, not absolute copy-number measurements. See
[Karyotype Tooltips](Karyotype-Tooltips).

## 11. Cohort mode

A multi-sample BAM (or several BAMs through the API) runs in cohort mode:

- median polish removes shared window and sample effects;
- recurrence masks use the cohort;
- calibration pools samples, or uses the selected controls;
- the result has one row per sample for the summary and one call table with a
  `sample` column.

Explicit negative controls improve small or positive-enriched cohorts. Leave
the control selection empty to pool every sample.

## Determinism

The analysis is deterministic for the same BAM, registry, parameters, and
package version. The production image sets `OMP_NUM_THREADS=1` at build and
runtime so a sample's result does not depend on the worker it ran on. Call
tables are ordered by sample, group, and window.

## Implementation map

| Stage | File |
|---|---|
| Header and samples | `R/bam-header.R` |
| Index | `R/bam-index.R` |
| Preflight | `R/preflight.R` |
| Assembly match | `R/assembly-match.R` |
| Windows | `R/windows.R` |
| GC | `R/gcrank.R` |
| Counts | `R/counts.R` |
| Metrics | `R/window-metrics.R` |
| Scoring | `R/scoring.R` |
| Masks | `R/masks.R` |
| Segmentation | `R/segmentation.R` |
| Calibration | `R/calibration.R` |
| Classification | `R/calls.R` |
| Placement | `R/assignment.R` |
| Placement calibration | `R/assignment-calibration.R` |
| Orchestration | `R/pipeline-bam.R` |

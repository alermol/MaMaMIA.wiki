# Results and Calls

An analysis returns a `BamAnalysisResult`: a named list of tables plus the
resolved assembly, registry, and provenance. The dashboard reads the same
tables that the export bundle writes.

## Result tables

| Field | Grain | Contents |
|---|---|---|
| `assembly` | one | Derived assembly: contigs, components, groups, pairs, copy numbers, GC indexes |
| `config` | one | Validated registry, including defaults and server limits |
| `bams` | one row per BAM | Path, sample, index path, target count |
| `samples` | one row per sample | Mode, window count, passing calls, high-confidence calls, masked fraction |
| `windows` | one row per contig window | Exact-N window coordinates, group, component, role, copy number |
| `gc` | one row per window | Reference GC aligned to the window grid |
| `metrics` | one row per sample × window | Count, covered bases, breadth, GC, MAPQ fraction, lambdas |
| `scores` | one row per sample × group × window | Score, residuals, component evidence, MAPQ fraction, copy estimates |
| `masks` | one row per group window | Mask probability, posterior, decision, source, version |
| `calibration` | one row per mode × length bin | Control count, empirical quantile, threshold, FDR, version |
| `calls` | one row per segment | Class, status, placement, dosage, evidence, calibration, coordinates |
| `provenance` | one | Versions, parameters, profile, config hash, mask/calibration versions, duration |

The call table is the primary review surface. Full column descriptions are in
[Call Fields](Call-Fields); the rest of this page explains how to read them.

## The four questions

A call answers four separate questions. Keep them separate during review.

1. **What is it?** Class, copy state, and class status.
2. **Where is it?** Group coordinates, recipient placement, donor contig.
3. **How strong is the evidence?** Score, residuals, calibration, MAPQ,
   component consistency.
4. **How much sequence changed?** Relative dosage and geometry.

A call can be confident as a class but ambiguous in placement, or confidently
placed but based on low-mappability windows.

## Class

`class` is the final call class after recipient assignment:

| Class | Meaning |
|---|---|
| `substitution` | Donor sequence replaces recipient sequence with a balanced total depth. |
| `addition` | Donor sequence is gained without a matching recipient loss. |
| `deletion` | Recipient sequence is lost; donor support is absent or weak. |
| `complex` | Total depth or geometry is inconsistent with a simple event, or the donor/recipient widths disagree. |
| `other` | A recipient gain or an unclassifiable event. |

`class_group` is the class before recipient assignment. It can differ from
`class`; for example, a group-level addition may become a substitution when a
matching recipient deletion is found.

`class_evidence` records the supporting side:

```text
donor | recipient | donor+recipient | total imbalance | none
```

Compound calls may append a reason, for example
`donor+recipient; total imbalance`.

## Class status and confidence

| Field | Values | Meaning |
|---|---|---|
| `class_confidence` | `high`, `moderate`, `low` | Confidence in the class assignment. |
| `class_status` | `confident`, `ambiguous`, `needs_review` | Review status after calibration and QC downgrades. |
| `confidence` | `high`, `moderate`, `low` | Legacy donor-effect confidence. |
| `component_status` | `consistent`, `heterogeneous` | Component agreement. |
| `mappability_status` | `ok`, `low` | High-MAPQ fraction at least 0.5. |

`class_status` is the field to triage first:

- **confident** — passing calibration and high class confidence.
- **ambiguous** — passing calibration but moderate class confidence, a
  component-heterogeneous call, or low mappability.
- **needs_review** — failed calibration, low class confidence, or a compound
  call.

`confidence` is not a substitute for `class_status`. A call with high donor
confidence can still be `ambiguous` because the class or placement is
uncertain.

## Copy state

`copy_state` is a separate axis from `class`:

| Value | Meaning |
|---|---|
| `balanced` | Donor gain with recipient loss; consistent with a substitution. |
| `gain` | Donor gain without recipient loss. |
| `loss` | Recipient loss without donor gain. |
| `compound` | Total depth imbalance or a complex class. |
| `neutral` | No strong copy-number signal. |

`copy_state_group` is the state before assignment. `total_evidence` records the
relative total-depth direction (`gain`, `loss`, `neutral`, or blank).

`copy_state` is a hypothesis about the copy configuration, not an absolute
copy-number measurement.

## Placement

| Field | Meaning |
|---|---|
| `recipient_component` | Copy set of the assigned recipient contig. |
| `recipient_chr_id`, `recipient_chr_name` | Assigned recipient contig. |
| `recipient_group` | Group of the assigned recipient contig. |
| `recipient_start_bp`, `recipient_end_bp` | Call interval on the assigned recipient contig. |
| `recipient_run_start_bp`, `recipient_run_end_bp` | Contiguous depletion run used for placement. |
| `recipient_deletion_width_bp` | Width of that run. |
| `recipient_assignment` | `assigned`, `ambiguous`, `cross_group`, or `no_recipient_loss`. |
| `recipient_cross_group` | TRUE when the host is outside the call's group. |
| `recipient_margin` | Score difference over the next candidate. |
| `recipient_weight` | Weight of the chosen host among plausible candidates. |
| `recipient_alternative`, `recipient_alternative_score` | Next-best host and its score. |
| `recipient_reliable`, `recipient_strong` | Candidate passed the reliability or stronger depletion screen. |

A cross-group call is a **translocation candidate**, not a confirmed
translocation. A `no_recipient_loss` call has no recipient deletion to anchor
it; it can still appear on an added donor chromosome.

## Evidence

| Field | Meaning |
|---|---|
| `score_mean` | Mean paired score across the call. |
| `donor_mean` | Mean donor-side residual. Positive means donor enrichment. |
| `recipient_mean` | Mean recipient-side residual. Negative means recipient loss. |
| `total_mean` | Mean relative total-depth residual. Positive means total gain. |
| `donor_component_spread` | Range of donor residuals across components. |
| `recipient_component_spread` | Range of recipient residuals across components. |
| `n_donor_supported` | Number of donor components supporting the call. |
| `mapq_fraction` | Mean high-MAPQ read fraction. |
| `n_windows` | Windows in the call. |

Component spreads above 2 log units or more than one supported donor component
flag `component_status = heterogeneous`.

## Calibration

| Field | Meaning |
|---|---|
| `length_bin` | Length bin used for calibration. |
| `threshold` | Calibrated threshold for this mode and bin. |
| `pass` | `score_mean > threshold`. |
| `method` | `paired_lr` or `donor_only`. |
| `mode` | `single` or `multi`. |
| `metric` | `breadth`, `count`, or `combined`. |

The **Passing only** switch is on by default in the dashboard. Turn it off to
inspect calls that failed calibration. The full, passing, review, and confident
sets are all written to the bundle.

## Dosage and geometry

| Field | Meaning |
|---|---|
| `recipient_copy_number` | Configured copy number of the recipient component. |
| `affected_fraction` | Estimated fraction of recipient copies affected. |
| `affected_copies` | Rounded affected copies, when the estimate is close enough. |
| `donor_copies` | Relative donor-copy estimate. |
| `dosage_confidence` | `high`, `moderate`, `low`, or `unavailable`. |
| `width_bp` | Call width in group coordinates; the donor segment width for a donor-supported call. |
| `recipient_width_overlap` | Reciprocal overlap of donor and recipient intervals. |
| `recipient_fraction_ratio` | Donor fraction divided by recipient-run fraction. |

A width ratio far from 1 or an overlap below 0.5 can turn a substitution into a
complex call.

## How to review a call

1. **Check `pass`.** If it is false, the call did not clear calibration.
2. **Read `class_status`.** Triage `confident`, then `ambiguous`, then
   `needs_review`.
3. **Check placement.** Prefer `assigned`; treat `cross_group` as a candidate
   and `no_recipient_loss` as an unanchored addition.
4. **Check `copy_state`.** A substitution should normally be `balanced`; a
   gain or loss should match the class.
5. **Check `component_status` and `mappability_status`.** Heterogeneous
   components or low MAPQ weaken a group-level call.
6. **Check dosage and geometry.** A well-supported substitution has a width
   ratio near 1, high overlap, and a plausible affected fraction.

## Common patterns

| Observation | Interpretation |
|---|---|
| `substitution`, `balanced`, `assigned` | Donor sequence replaces recipient sequence. |
| `addition`, `gain`, `no host` | Donor sequence is gained without a matching loss. |
| `deletion`, `loss`, `assigned` | Recipient sequence is lost. |
| `complex`, `compound`, `needs_review` | Total depth or geometry is inconsistent with a simple event. |
| `ambiguous` plus `recipient_alternative` | A host exists, but the margin is small. |
| `cross_group` | Best host outside the group; translocation candidate. |
| `components heterogeneous` | A component-specific event may be hidden by the group score. |
| `mappability low` | The BAM-derived MAPQ fraction is below 0.5. |

## Export and reproducibility

The Export tab writes the full call table, passing and confident subsets, BEDPE
and BED tracks, karyotype SVGs, QC tables and plots, calibration, provenance,
and `report.html`. The result bundle uses descriptive column names; the raw
call table keeps the short names listed in [Call Fields](Call-Fields).

See [Export Bundle](Export-Bundle) for the file tree and
[Karyotype Tooltips](Karyotype-Tooltips) for the same concepts in card form.

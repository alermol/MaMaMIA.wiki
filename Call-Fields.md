# Call Fields

The raw `BamAnalysisResult$calls` table and the dashboard's Calls tab use short
column names such as `class`, `score_mean`, and `recipient_assignment`. The
result bundle renames them to descriptive names such as `call_class`,
`mean_introgression_score`, and `recipient_assignment_status`.

BEDPE files also use the descriptive names, with the interval aliases
`chr_id.don`, `start.don`, `stop.don`, `chr_id.rec`, `start.rec`, and
`stop.rec`.

## Column dictionary

| Raw column | Bundle column | Meaning |
|---|---|---|
| `sample` | `sample_name` | Sample name read from the BAM @RG SM tag. |
| `group` | `chromosome_group` | Chromosome homology group used for scoring and segmentation, for example 7. |
| `start_iid` | `start_window_index` | First analysis window index in the call, zero-based within the group. |
| `end_iid` | `end_window_index` | Last analysis window index in the call, zero-based and inclusive. |
| `start_bp` | `group_start_bp` | Call start in group-level coordinates, in base pairs, scaled to the donor group length. |
| `end_bp` | `group_end_bp` | Call end in group-level coordinates, in base pairs. |
| `width_bp` | `call_width_bp` | Call width in base pairs, calculated as end_bp minus start_bp. |
| `score_mean` | `mean_introgression_score` | Mean introgression score across the call; higher values mean stronger donor evidence. |
| `donor_mean` | `mean_donor_residual` | Mean donor residual across the call; positive values mean donor enrichment. |
| `recipient_mean` | `mean_recipient_residual` | Mean recipient residual across the call; negative values mean recipient loss. |
| `total_mean` | `mean_total_depth_residual` | Mean total-depth residual across the call; positive values mean a total gain and negative values a total loss. |
| `donor_component_spread` | `donor_component_spread` | Spread of donor residuals across donor copy sets; large values flag component heterogeneity. |
| `recipient_component_spread` | `recipient_component_spread` | Spread of recipient residuals across recipient copy sets; large values flag component heterogeneity. |
| `n_donor_supported` | `supporting_donor_components` | Number of donor copy sets that support the call. |
| `mapq_fraction` | `high_mapq_read_fraction` | Mean fraction of high-MAPQ reads across the call; values below 0.5 flag low mappability. |
| `n_windows` | `windows_in_call` | Number of analysis windows covered by the call. |
| `method` | `scoring_method` | Scoring method: paired_lr for a paired donor/recipient log ratio, or donor_only. |
| `mode` | `analysis_mode` | Analysis mode: single for one sample, or multi for a cohort. |
| `metric` | `coverage_metric` | Coverage metric used for scoring: breadth, count or combined. |
| `length_bin` | `call_length_bin` | Segment-length bin used to select the calibration threshold. |
| `threshold` | `calibration_threshold` | Calibrated score threshold for this call's mode and length bin. |
| `pass` | `passes_calibration` | TRUE when score_mean exceeds the calibrated threshold. |
| `class` | `call_class` | Final call class after recipient assignment: substitution, addition, deletion, complex or other. |
| `class_evidence` | `call_class_evidence` | Evidence that supported the call: donor, recipient, donor+recipient, total imbalance or none. |
| `copy_state` | `copy_number_state` | Copy-number interpretation: balanced, gain, loss, compound or neutral. |
| `total_evidence` | `total_depth_evidence` | Total-depth evidence: gain, loss, neutral, or blank when unavailable. |
| `class_confidence` | `call_class_confidence` | Class-level confidence: high, moderate or low. |
| `class_status` | `review_status` | Review status: confident, ambiguous or needs_review. |
| `component_status` | `component_consistency` | Component consistency: consistent or heterogeneous. |
| `mappability_status` | `mappability_quality` | Mappability flag: ok or low; low means the high-MAPQ read fraction is below 0.5. |
| `confidence` | `donor_confidence` | Legacy donor-effect confidence: high, moderate or low. |
| `class_group` | `group_level_call_class` | Group-level call class before recipient assignment. |
| `recipient_component` | `recipient_copy_set` | Copy-set label of the assigned recipient contig. |
| `recipient_chr_id` | `recipient_contig_id` | Assembly contig identifier of the assigned recipient. |
| `recipient_chr_name` | `recipient_chromosome` | Display name of the assigned recipient contig. |
| `recipient_group` | `recipient_chromosome_group` | Homology group of the assigned recipient contig; differs from chromosome_group for cross-group placements. |
| `recipient_start_bp` | `recipient_start_bp` | Start of the corresponding interval on the assigned recipient contig, in base pairs. |
| `recipient_end_bp` | `recipient_end_bp` | End of that interval on the assigned recipient contig, in base pairs. |
| `recipient_run_start_bp` | `recipient_deletion_run_start_bp` | Start of the contiguous recipient depletion run used for assignment, in base pairs. |
| `recipient_run_end_bp` | `recipient_deletion_run_end_bp` | End of that depletion run, in base pairs. |
| `recipient_deletion_width_bp` | `recipient_deletion_run_width_bp` | Width of the recipient depletion run, in base pairs; blank when no run was found. |
| `recipient_expected_breadth` | `recipient_expected_breadth` | Baseline breadth expected for the recipient contig. |
| `recipient_observed_breadth` | `recipient_observed_breadth` | Mean breadth observed inside the call interval on the recipient contig. |
| `recipient_mapq_fraction` | `recipient_high_mapq_read_fraction` | Mean high-MAPQ read fraction in the recipient interval. |
| `recipient_copy_number` | `recipient_component_copy_number` | Configured copy number of the recipient component, default 2. |
| `recipient_mean_depletion` | `recipient_mean_depletion` | Mean corrected log-depth depletion in the recipient interval; positive values mean loss. |
| `recipient_depletion_se` | `recipient_depletion_standard_error` | Standard error of the mean recipient depletion. |
| `recipient_depletion_lower` | `recipient_depletion_lower_bound` | Lower confidence bound of the recipient depletion estimate. |
| `recipient_depletion_z` | `recipient_depletion_z_score` | Z score of the recipient depletion estimate. |
| `recipient_width_overlap` | `recipient_width_reciprocal_overlap` | Reciprocal overlap between the donor segment and the recipient depletion run, from 0 to 1. |
| `recipient_fraction_ratio` | `donor_to_recipient_width_ratio` | Donor width fraction divided by recipient run width fraction; values near 1 mean matched widths. |
| `donor_copies` | `estimated_donor_copies` | Estimated number of donor copies in the call. |
| `copy_state_group` | `group_level_copy_state` | Copy state before recipient assignment. |
| `affected_fraction` | `affected_copy_fraction` | Estimated fraction of recipient copies affected by the event. |
| `affected_copies` | `affected_copy_number` | Estimated number of recipient copies affected; blank when the estimate is too uncertain. |
| `dosage_confidence` | `dosage_estimate_confidence` | Dosage confidence: high, moderate, low or unavailable. |
| `recipient_weight` | `recipient_assignment_weight` | Weight of the chosen recipient among plausible candidates, from 0 to 1. |
| `recipient_margin` | `recipient_assignment_margin` | Score difference between the chosen recipient and the best alternative; larger values are more decisive. |
| `recipient_assignment` | `recipient_assignment_status` | Recipient placement outcome: assigned, ambiguous, cross_group or no_recipient_loss. |
| `recipient_cross_group` | `recipient_is_cross_group` | TRUE when the assigned recipient contig is outside the call's homology group. |
| `recipient_reliable` | `recipient_candidate_reliable` | TRUE when the recipient candidate passed the calibrated reliability screen. |
| `recipient_strong` | `recipient_candidate_strong` | TRUE when the recipient candidate passed the stronger depletion screen. |
| `recipient_alternative` | `alternative_recipient_chromosome` | Display name of the next-best recipient contig, when available. |
| `recipient_alternative_score` | `alternative_recipient_score` | Assignment score of the next-best recipient contig. |
| `donor_component` | `donor_copy_set` | Copy-set label of the donor contig that contributed the call. |
| `donor_chr_id` | `donor_contig_id` | Assembly contig identifier of the donor contig. |
| `donor_chr_name` | `donor_chromosome` | Display name of the donor contig. |
| `donor_start_bp` | `donor_start_bp` | Donor segment start in base pairs. |
| `donor_end_bp` | `donor_end_bp` | Donor segment end in base pairs. |

## Conventions

- Columns ending in `_bp` are base pairs.
- Fractions, breadths, overlaps, and weights are between 0 and 1.
- Scores and residuals are on the log scale unless noted.
- A blank value in a CSV or BEDPE means unavailable or not applicable.
- `group_*` coordinates are in the homology-group space used for scoring.
  Use `recipient_*` for the assigned recipient contig and `donor_*` for the
  donor segment.
- `pass`/`passes_calibration` is the calibrated detection decision.
  `class_status`/`review_status` is the review classification and is a
  separate field.
- `class_group` is the class before placement; `class` is the final class.
- `copy_state_group` is the copy state before placement; `copy_state` is the
  final state.
- `confidence` is the legacy donor-effect confidence; `class_confidence` is
  the class-level confidence.
- `affected_copies`, `affected_fraction`, `donor_copies`, and
  `dosage_confidence` are relative estimates, not absolute copy numbers.

## Where the fields appear

| Surface | Columns |
|---|---|
| Dashboard Calls tab | Brief columns by default; every other diagnostic column is available through **Additional columns**. |
| `calls-full.csv` | Every call for one sample, every column, descriptive names. |
| `calls-passing.csv` | Rows where `passes_calibration` is TRUE. |
| `calls-confident.csv` | Passing rows with `review_status = confident`. |
| `calls-review.csv` | Every call outside the confident set. |
| `calls-*.bedpe` | Interval plus descriptive call fields. |
| `qc/component-evidence.csv` | Per-call, per-donor-component evidence. |

See [Results and Calls](Results-and-Calls) for interpretation and
[Export Bundle](Export-Bundle) for the file layout.

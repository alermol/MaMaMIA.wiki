# Analysis Profiles

A profile bundles the parameters that change the candidate set: resolution,
window metric, score, donor aggregation, masking, segmentation, and
calibration. Profiles are starting points, not locked presets. Every value can
be edited under **Advanced**; any change makes the effective run **Custom**
while remembering the profile it was based on.

The registry supplies the allowed resolutions and the default parameter values.
The profile supplies the values used for a named run.

## Profile matrix

| Parameter | Balanced | Sensitive | CNV robust | Complex |
|---|---:|---:|---:|---:|
| Windows per chromosome | 1,000 | 100 | 100 | 1,000 |
| Metric | `breadth` | `combined` | `breadth` | `combined` |
| Score | `paired_log_ratio` | `paired_log_ratio` | `donor_only` | `paired_log_ratio` |
| Donor aggregation | `max` | `max` | `max` | `max` |
| MAPQ | 20 | 20 | 20 | 20 |
| Mask physical fallback | 1 Mb | 1 Mb | 1 Mb | 1 Mb |
| Mask recurrence threshold | 0.4 | 0.4 | 0.4 | 0.4 |
| Calibration FDR | 0.01 | 0.01 | 0.01 | 0.01 |
| Calibration floors | 2.0, 1.5, 1.2, 1.0, 0.5 | 1.5, 1.2, 1.0, 0.8, 0.4 | 1.5, 1.2, 1.0, 0.8, 0.4 | 2.0, 1.5, 1.2, 1.0, 0.5 |
| Minimum call length | 5 Mb | 5 Mb | 5 Mb | 5 Mb |
| Merge gap | 100 windows | 100 windows | 100 windows | 100 windows |

All profiles use `recipient_aggregation = mean` and the registry's length bins
(default `5, 10, 25, 50, 100, Inf` Mb).

## Balanced

**Default candidate discovery for normal or high coverage.**

- 1,000 windows per chromosome gives good breakpoint resolution.
- Breadth is robust to local read-depth fluctuations and GC bias after
  correction.
- The paired donor/recipient log-ratio uses both sides of the event.
- Max donor aggregation prevents one strongly supported donor component from
  being diluted by the others.

Use Balanced first unless coverage is low or the recipient is copy-number
variable.

## Sensitive

**Relaxed, low-resolution discovery for low-coverage samples.**

- 100 windows per chromosome increases reads per window and reduces noise.
- `combined` uses a geometric mean of breadth and count depth.
- Relaxed calibration floors (`1.5 ... 0.4`) admit weaker segments.
- More sensitive than Balanced, with a higher chance of extra calls.

The validation study recovered all 12 target events with combined low-coverage
profiles, at the cost of more passing calls per run. Use it when recall matters
more than a small increase in candidates, and review the call table.

## CNV robust

**Donor-only scoring when recipient copy number varies.**

- 100 windows per chromosome.
- `donor_only` removes the recipient denominator from the score, so a
  recipient gain or loss does not cancel a donor signal.
- Relaxed floors match the low-coverage setting.

Use it when the recipient genome is aneuploid, segmentally duplicated, or
otherwise copy-number unstable. Placement still uses recipient depletion, so
review `recipient_assignment` carefully.

## Complex

**Combined scoring for multi-component donors.**

- 1,000 windows per chromosome.
- `combined` metric for breadth and count evidence.
- Default floors and masking for a high-coverage run.

Use it for multi-component donors where a single component may carry the
event. The group-level score still aggregates components by `max`; inspect
`component_status` and `qc/component-evidence.csv` for component-specific
signals. Isolating a donor component through the programmatic API is the
cleanest way to resolve a heterogeneous call.

## Custom

Selecting **Custom** in the profile list does not reset the form; it is the
status shown when the current values differ from the selected profile. Editing
any Advanced value changes the effective profile to Custom.

- Bold labels are the selected profile's defaults.
- Highlighted labels are changed values.
- **Reset all to defaults** restores every profile parameter and clears the
  calibration controls.
- The run provenance records both the effective profile and the base profile.
- `run/profile-parameters.csv` in the bundle lists every parameter, its
  default, and whether it was changed.

## Resolution constraints

The profile resolution must be allowed by the registry:

- `windows_per_chromosome` must be between the smallest and largest
  `allowed_windows` value;
- it must land on the registry's 10-window step;
- every contig must be at least as long as the largest allowed value.

If a profile uses a resolution the registry does not allow, the run is refused
with an `MaMaMIAProfileError` naming the allowed range. A registry with
`allowed_windows: [1000]` therefore supports Balanced and Complex, but not the
100-window Sensitive or CNV robust profiles.

## Choosing a profile

| Situation | Start with |
|---|---|
| First pass on normal or high coverage | Balanced |
| Low coverage, weak candidates, or a need for recall | Sensitive |
| Recipient aneuploidy or copy-number instability | CNV robust |
| Multi-component donor, possible component-specific event | Complex |
| A known component or resolution question | Custom, or the programmatic API with explicit components |

Profile names are recorded in the result provenance. Reproduce a run by using
the same profile and the same registry, or by replaying the parameters from
`run/profile-parameters.csv`.

See [Method](Method) for what each parameter changes and
[Validation](Validation) for the evidence behind the presets.

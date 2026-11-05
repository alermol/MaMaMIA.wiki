# Karyotype

The Karyotype tab is the visual summary of one sample. It is a vertical,
group-aware view of the recipient assembly, with full-chromosome donor
additions placed next to their chromosome group.

![The Karyotype tab](images/dashboard-overview.png)

*Heatmap mode on the bundled example data. Each recipient contig is drawn as a
bar per configured copy; added donor chromosomes appear beside their group.*

## Layout

Chromosomes are shown in assembly-configuration order, not lexical order. Each
configured copy of a contig is drawn separately, so a diploid contig appears as
a pair with a small gap; a larger gap separates chromosome groups. The bottom
labels use the contig display names (`1A`, `1B`, `1R`, and so on).

Each bar is scaled by its configured length. The vertical position of a call
along the bar is its relative position along the contig, so chromosomes of
different lengths remain comparable as fractions.

The payload is built per sample and copy. A call is attached to the chromosome
it belongs to:

- recipient calls attach to the assigned recipient contig;
- calls with `recipient_assignment = "no_recipient_loss"` are excluded from
  recipient bars but can appear on added donor chromosomes;
- full-chromosome additions add the donor contig as a new pair;
- full-chromosome balanced substitutions mark the replaced recipient copy as
  deleted and add the donor chromosome.

## Heatmap mode

Heatmap mode colors every window by its score.

- The color scale is centered at zero: blue is negative, red is positive, and
  the neutral color is the page background.
- The legend limit is the 99th percentile of absolute scores, with a minimum
  of 0.5. This keeps one extreme window from flattening the rest of the plot.
- Hovering shows the call card plus a position block with the hovered position
  and score.
- Uncalled windows still show the score profile, so subtle signals are visible
  before they become calls.

Use Heatmap mode to inspect the score landscape, breakpoints, and the evidence
behind a call.

## Calls mode

Calls mode draws the called segments instead of per-window scores.

| Class | Accent color |
|---|---|
| Substitution | Orange |
| Addition | Blue |
| Deletion | Red |
| Complex | Amber |
| Other | Purple |

Calls are drawn at their relative donor or recipient interval. The tooltip
shows the call card without the heatmap position block.

Use Calls mode to review the call set, class composition, and placement at a
glance.

## Deleted and added chromosomes

| Visual | Meaning |
|---|---|
| Solid bar, no outline | Normal recipient chromosome |
| Dashed outline, muted fill | Deleted recipient chromosome |
| Dashed outline, blue-tinted fill | Added donor chromosome |

A recipient chromosome is marked deleted when its mean breadth is below 0.001
**and** below 10% of the sample's median recipient breadth. The relative rule
prevents a globally shallow sample from losing every chromosome.

A full-chromosome call is a passing call that starts at the first window and
covers at least 95% of the group. A full addition or substitution whose donor
mean is above 0.5 adds the donor chromosome. A full substitution also marks the
assigned recipient copy as deleted. If the assigned recipient is ambiguous, the
code only marks a recipient copy when the group contains a single contig, so a
multi-homoeolog group is not incorrectly dashed.

## Filters and dimming

The view filters above the tabs apply to the karyotype:

- class, class status, copy state, confidence;
- passing only;
- minimum call width.

Clicking a chromosome bar sets the chromosome-group filter. All other groups
are dimmed rather than removed, so the full karyotype stays visible. Clicking
the background clears the group filter.

The filters also drive **Current view** and the Calls table. **Full view**
ignores filters and contains every call for the sample.

## SVG export

The toolbar has two downloads:

| Button | Contents |
|---|---|
| Current view | The karyotype as currently filtered and displayed, including the selected group dimming and mode. |
| Full view | Every call for the current sample, ignoring filters and group dimming. |

The result bundle adds a third, `karyotype-confident.svg`, built from the
passing confident calls. The static SVGs use the same chromosomes, calls, and
palette as the interactive widget, so they can be used in reports and
supplements.

The bundle also writes `karyotype-current.svg` (the filtered view) and
`karyotype-full.svg` (all calls). See [Export Bundle](Export-Bundle).

## What the karyotype does not show

- It shows the **recipient** karyotype plus full-chromosome donor additions.
  It does not draw the complete donor karyotype.
- It does not show absolute copy number; dosage is relative to the configured
  copy number.
- It does not split a group-level call into component-specific events. Use
  `component_status`, the tooltip, and `qc/component-evidence.csv`.
- It does not display mappability tracks. Low mappability is a call-level flag.

For the field-by-field card reference, see
[Karyotype Tooltips](Karyotype-Tooltips). For the algorithm that produces the
payload, see [Method](Method) and `R/karyotype.R`.

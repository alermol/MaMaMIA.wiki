# Karyotype Tooltips

The karyotype tooltip is the in-app field guide for a single call or chromosome.
This page is the complete reference; the card follows the current dashboard
filters and rendering.

See [Karyotype](Karyotype) for plot modes, chromosome states, and exports.

![A call card over the karyotype](images/dashboard-karyotype-tooltip.png)

*The call card on the bundled example data. Placement, evidence, and geometry
are described below.*

A call card answers three questions:

1. What is the call?
2. Where was it placed?
3. How strong and how large is the evidence?

The card appears when the pointer is over a chromosome bar in the **Karyotype**
tab. A call that is not rendered in the current karyotype does not appear. The
**Tooltip help** button beside the plot controls opens the in-app guide.

## Card anatomy

A call card has up to five blocks:

```text
header
placement
evidence
geometry
position (heatmap mode only)
footer
```

Empty fields are omitted. The geometry block is omitted when no geometry field
is available.

## Header

| Element | Source | Meaning |
|---|---|---|
| Class title | `class` | `substitution`, `addition`, `deletion`, `complex`, or `other`; also the card accent |
| Status pill | `class_status`, falling back to `class_confidence` | `confident`, `ambiguous`, or `needs_review` |
| Subtitle | sample, group, and donor span | Sample name, chromosome group, and the donor interval when donor-supported |

The status pill describes confidence in the class, not confidence in the
recipient placement. A confident substitution can still have an ambiguous host.

## Placement

| Row | Source fields | Meaning |
|---|---|---|
| `Recipient` | `recipient_chr_name`, `recipient_group`, `recipient_start_bp`, `recipient_end_bp` | Assigned recipient contig and interval, shown when the call has recipient support |
| `Donor` | `donor_chr_name`, `donor_group`, `donor_start_bp`, `donor_end_bp` | Donor contig and interval, shown when the call has donor support |
| `Relation` | `cross_group`, `recipient_assignment` | `same group`, `cross-group`, or `not placed` |
| `Assignment` | `recipient_assignment`, `recipient_margin` | Placement state and margin when finite |
| `Group class` | `class_group`, `class` | Shown when placement changed the class |
| `Alternative` | `recipient_alternative` | Next-best host for an ambiguous assignment |

When neither side has support, the block says
`No donor or recipient segment assigned.`

Assignment labels:

| Value | Label |
|---|---|
| `assigned` | `assigned` |
| `cross_group` | `cross-group candidate` |
| `ambiguous` | `ambiguous` |
| `no_recipient_loss` | `no host` |
| missing | `group only` |

A cross-group result is a translocation candidate, not a confirmed placement.
`no host` means no recipient deletion anchors the call; a donor-only addition
can still be placed on an added donor bar.

## Evidence

The evidence block starts with four metric cards:

| Metric | Source | Meaning |
|---|---|---|
| `Score` | `score_mean` | Paired donor/recipient score |
| `Donor` | `donor_mean` | Mean donor-side residual; positive is enrichment |
| `Recipient` | `recipient_mean` | Mean recipient-side residual; negative is loss |
| `Total` | `total_mean` | Relative total-depth residual |

Values use two decimals and signed colours.

Chips appear only when their condition holds:

| Chip | Source | Condition |
|---|---|---|
| `class confidence high/moderate/low` | `class_confidence` | Present |
| `evidence donor/recipient/donor+recipient/none` | `class_evidence` | Present; compound calls append the reason |
| `copy balanced/gain/loss/compound/neutral` | `copy_state` | Present |
| `total gain/loss` | `total_evidence` | Not neutral |
| `components heterogeneous` | `component_status` | `heterogeneous` |
| `low mappability` | `mappability_status` | `low` |
| `not passing` | `pass` | Call does not pass calibration |

`copy_state` is a hypothesis about relative copy configuration, not an absolute
copy-number measurement. `components heterogeneous` means the component spread
exceeds the configured cutoff or more than one donor component supports the
group-level call. `low mappability` means the BAM high-MAPQ fraction is below
0.5.

## Geometry

| Row | Source | Meaning |
|---|---|---|
| `Donor width` or `Call width` | `width_bp` | Donor segment width, or group-level call width without donor support |
| `Recipient run` | `recipient_deletion_width_bp` | Recipient depletion run used for placement |
| `Overlap` | `recipient_width_overlap` | Reciprocal overlap of donor and recipient intervals |
| `Width ratio` | `recipient_fraction_ratio` | Donor fraction divided by recipient-run fraction |

A width ratio far from 1 or an overlap below 0.5 can turn a substitution into
`complex`.

## Position block

The position block appears only in **Heatmap** mode:

- `Position`: hovered position along the chromosome, formatted as bp, kb, or Mb;
- `Score`: heatmap score at that relative position.

In **Calls** mode the card ends with the footer.

## Footer

The footer says `Click to filter this group`. Clicking the chromosome sets the
group filter; clicking the background clears it.

## No-call card

When the pointer is not over a call, the tooltip becomes a chromosome card:

```text
UNPLACED DONOR                    [ no call ]
example-sample · group 1 · 1.9 kb

CHROMOSOME
Component  A
State      unplaced donor chromosome
Length     20.0 kb

CALL
No assigned donor segment at this position.
```

Chromosome states:

| State | Header title | `State` row |
|---|---|---|
| Recipient | `recipient chromosome` | `recipient chromosome` |
| Deleted recipient | `deleted recipient` | `deleted recipient (no coverage)` |
| Added donor | `added donor` | `added donor chromosome` |
| Unplaced donor | `unplaced donor` | `unplaced donor chromosome` |

There is no Homolog row: each chromosome is drawn once.

The `CALL` section appears in Calls mode. In Heatmap mode the position block is
shown instead.

## Formatting rules

- Genomic distances use `Mb`, `kb`, or `bp`.
- Signed residuals and margins use two decimals and an explicit `+` for positive
  values.
- Percentages are rounded to whole numbers.
- Missing numeric values show `NA` in metric cards and are omitted from rows.
- The card is 340 px wide, capped to the viewport, and flipped near viewport
  edges.
- `pointer-events: none` keeps the card from blocking chromosome hover.

## Visual encoding

- The left border and class title use the class colour from the karyotype
  palette.
- The status pill uses green for confident, amber for ambiguous, red for needs
  review, and grey for no call.
- Metric cards use a four-column grid; chips wrap below the metrics.
- Placement and geometry use a two-column label/value grid.

## Data flow

```text
BamAnalysisResult$calls
        │
        ▼
karyotype_payload() in R/karyotype.R
  attaches calls to recipient, added donor, or unplaced bars
  resolves the display scene in R/karyotype-scene.R
        │
        ▼
call_tooltip() in R/call-tooltip.R
  resolves accent, title, status, subtitle, sections, rows, metrics, chips
        │
        ▼
describe() in mamamiaKaryotypeCard.js
  renders the resolved tooltip model
```

The JavaScript renders the tooltip object carried by each payload call. It does
not inspect canonical call fields for the matched-call card. Old payloads
without a resolved tooltip show a minimal unavailable-details message.

## Reading examples

| Card state | Interpretation |
|---|---|
| `substitution`, `balanced`, `assigned` | Donor sequence replaces recipient sequence with neutral total depth |
| `addition`, `gain`, `no host` or `assigned` | Donor sequence is gained without a matching recipient loss |
| `deletion`, `loss`, `assigned` | Recipient sequence is lost; donor support is absent or weak |
| `complex`, `compound`, `needs_review` | Total depth or geometry is inconsistent with a simple substitution |
| `ambiguous` with `Alternative` | A host exists, but the margin over the next candidate is small |
| `cross-group candidate` | Best host is outside the call's group; treat as a translocation candidate |
| `not passing` chip | Segment did not pass calibrated detection |

## Limitations

- The card describes group-level evidence. A component-specific event appears
  only as `components heterogeneous`.
- Total depth is relative; the card cannot report an absolute total copy number.
- `low mappability` is a MAPQ-based proxy, not a full mappability track.
- Homoeolog identity is available only when the registry declares separate
  homoeolog contigs.
- `class_status` and `recipient_assignment` answer different questions. Read
  both before treating a call as confirmed.

## Implementation and tests

| Concern | File |
|---|---|
| Payload construction | `R/karyotype.R` |
| Display policy and scene | `R/karyotype-scene.R` |
| Tooltip projection | `R/call-tooltip.R` |
| Card renderer | `www/htmlwidgets/mamamiaKaryotypeCard.js` |
| Card layout | `www/htmlwidgets/mamamiaKaryotypeCard.css` |
| Tooltip tests | `tests/testthat/test-call-tooltip.R` |

The widget binding asset is `0.1.4`; the CSS dependency remains `0.1.0`.
JavaScript syntax is checked with `node --check`.

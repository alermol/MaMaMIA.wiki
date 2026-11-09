# Karyotype

The Karyotype tab is a vertical, group-aware view of one sample's recipient
assembly, with donor chromosomes placed beside their chromosome group. Each
configured chromosome is drawn once, not once per copy.

![The Karyotype tab](images/dashboard-overview.png)

*Heatmap mode on the bundled example data. Recipient chromosomes, deleted
recipients, added donors, and the Hide deletions/Hide unplaced controls are
visible.*

## Layout

Chromosomes follow assembly-configuration order, not lexical order. A chromosome
group can contain several homoeologs, such as 1A, 1B, and 1D; each contig is one
bar. The bottom labels use the contig display names.

Each bar is scaled by its configured length. The vertical position of a call
along the bar is its relative position along the contig, so chromosomes of
different lengths remain comparable as fractions.

A call is attached to the chromosome where it can be drawn:

- recipient calls attach to the assigned recipient contig;
- donor-only calls can attach to an added donor chromosome;
- calls with no recipient host and no added-donor placement are **unplaced** and
  are hidden by default.

## Plot modes

| Mode | Shows |
|---|---|
| Heatmap | Per-window score profile, with call tooltips and a position/score block |
| Calls | Called segments, class colours, and the class legend |

The Call table follows the current plot: it lists only calls that are rendered
somewhere in the current karyotype view.

![Calls mode](images/dashboard-karyotype-calls.png)

*Calls mode. Each segment keeps its class colour; added donor bases use the
light-blue state colour.*

## Chromosome states

| State | Calls mode | Heatmap mode |
|---|---|---|
| Recipient chromosome | Neutral bar | Neutral bar with score bins |
| Deleted recipient | Dashed outline, muted fill | Muted bar, no score bins |
| Added donor | Light-blue base; calls keep class colours | Zero-coverage fill outside score bins |
| Unplaced donor | Grey dashed bar; calls keep class colours | Zero-coverage fill outside score bins |

The legend adds **Unplaced donor** only when unplaced rendering is visible.

### Added donors

A donor chromosome is added when a passing addition or substitution places donor
material on it:

- a full-chromosome call covers at least 95% of its donor coordinate space, or
  the recipient loss covers at least 95% for a substitution;
- a partial addition gets its own donor bar once its passed donor segments cover
  at least 20% of that donor;
- smaller additions stay as overlays on the recipient bar;
- a full substitution marks the replaced recipient chromosome deleted and adds
  the donor chromosome beside the group.

Added donor bars show only the observed call interval in class colour. In calls
mode the chromosome base is the light-blue added-donor state; in heatmap mode the
base outside score bins is the zero-coverage colour.

## Hide deletions

The **Hide deletions** switch beside the plot buttons removes deletion evidence
from the current view:

- a fully deleted recipient chromosome is not drawn;
- a substitution recipient is removed while its added donor takes the slot;
- a partial deletion interval is spliced out, the remaining bar closes the gap,
  and calls and scores are remapped into the shortened chromosome.

![Hide deletions](images/dashboard-hide-deletions.png)

*Deletions shown versus Hide deletions on. The counter reports the omitted
segments.*

The counter reports `N segments omitted`; full exports keep the deletion
evidence.

## Hide unplaced

The **Hide unplaced** switch is on by default.

- A call is unplaced only when it cannot be drawn on a recipient chromosome or
  an added donor bar.
- Donor-only additions with a passing call and donor gain are placed on added
  donor bars and remain visible.
- When the switch is off, unplaced calls appear on neutral **Unplaced donor**
  bars. The counter changes from `N unplaced hidden` to `N unplaced shown`.
- The Calls table includes unplaced rows only while they are rendered; the full
  bundle export keeps every call.

![Unplaced calls](images/dashboard-unplaced.png)

*Hide unplaced on versus off. Neutral bars show calls that have no placed
recipient or donor position.*

## Filters and dimming

The view filters above the tabs apply to the karyotype and the Calls table:

- class, class status, copy state, confidence;
- passing only;
- minimum call width.

Clicking a chromosome bar sets the chromosome-group filter. Other groups are
dimmed rather than removed, so the full karyotype stays visible. Clicking the
background clears the group filter.

## SVG export

| Button | Contents |
|---|---|
| Current view | The karyotype as filtered and displayed, including selected group dimming and plot mode |
| Full view | Every renderable call for the current sample, ignoring display filters |

The result bundle adds:

- `karyotype-current.svg`: the filtered view;
- `karyotype-full.svg`: every renderable call;
- `karyotype-confident.svg`: passing confident calls;
- `karyotype-actual.svg`: confident calls with deleted chromosomes and deletion
  segments removed.

Static SVGs use the same scene, colours, labels, and call styles as the
interactive widget. See [Export Bundle](Export-Bundle).

## What the karyotype does not show

- It shows the recipient karyotype plus donor chromosomes placed by calls, not
  the complete donor karyotype.
- It does not estimate absolute copy number.
- It does not split a group-level call into component-specific events. Use
  `component_status`, the tooltip, and `qc/component-evidence.csv`.
- It does not display mappability tracks. Low mappability is a call-level flag.
- It does not draw calls whose position is undefined unless unplaced rendering is
  switched on.

For the field-by-field card reference, see
[Karyotype Tooltips](Karyotype-Tooltips). For the algorithm that produces the
payload, see [Method](Method) and `R/karyotype.R`.

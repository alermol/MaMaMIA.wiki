# Dashboard Guide

The dashboard is a single page with four regions:

| Region | Contents |
|---|---|
| Header | MaMaMIA identity, version, and the breadth-aware mapping tagline |
| Sidebar | Input, analysis profile, assembly, advanced parameters, run button |
| Main area | View filters and the **Karyotype**, **Calls**, and **Export** tabs |
| Footer | Preflight status and a collapsible calculation log |

The sidebar is revealed progressively. Before a BAM passes preflight, only the
input controls are shown. After **Preflight OK**, the Analysis, Assembly, and
Advanced panels appear. If preflight fails, a recovery card explains the
problem and can reopen the relevant panel.

![The dashboard after a run](images/dashboard-overview.png)

*The Karyotype tab on the bundled example data. The filters above the tabs
apply to the karyotype and the Calls table.*

## Input

The upload control accepts one `.bam` file by drag and drop or the file
chooser. The browser checks the file size before upload when the deployment
publishes a limit; the server checks it again.

- **Example data** loads the bundled pre-computed example. The button toggles
  to **Clear example data** while active.
- **Preflight OK** means the header was parsed, the sample set was resolved,
  the assembly matched, and the index is ready.
- The calculation log records the match, warnings, samples, and target counts.
- Uploaded files are staged into a private session directory. The source
  upload directory is never written to, and the staged BAM and CSI index are
  removed when the session ends.
- If a BAM is too large, the recovery card links to
  [bamhusk](https://github.com/alermol/bamhusk) and shows the slimming command.
  See [Inputs and Assemblies](Inputs-and-Assemblies).

## Analysis

The **Analysis** panel selects a named profile.

| Profile | Default use |
|---|---|
| Balanced | Normal or high coverage; the first choice for most data |
| Sensitive | Low coverage or subtle candidates; lower resolution and relaxed floors |
| CNV robust | Recipient copy-number variation; donor-only scoring |
| Complex | Multi-component donors; combined breadth/count scoring |
| Custom | Shown automatically after any Advanced value differs from the profile |

The caption below the selector states the profile description, or that the run
is Custom and which profile it is based on. The exact parameter matrix is in
[Analysis Profiles](Analysis-Profiles).

The bundled example is fixed to Balanced and cannot be changed.

## Assembly

After preflight, the **Assembly** panel provides:

- **Recipient species** and **Donor species** selectors. The two species must
  be different. After a BAM is uploaded, the dashboard matches its header
  against every configured species pair and preselects the exact pair. The
  current donor is kept when it participates in the match, so a new recipient
  is selected without changing the donor. You can override either selector.
- **Swap donor and recipient**, which reverses the comparison without
  reselecting the species.
- A read-only assembly summary with the assembly label and key, a description
  that includes the selected components, the donor and recipient contigs, the
  representative contig pairs, and the window count at each allowed
  resolution.
- An **unpaired** note when a contig has no counterpart in its chromosome
  group.

The dashboard analyses every component declared for each selected species.

Changing the species pair, profile, resolution, or any Advanced value clears
the current result until the new combination has been run. A previously
analysed combination is restored from the in-session result cache (up to three
results) without recomputation.

## Advanced

Every profile parameter is editable under **Advanced**:

| Group | Control | Meaning |
|---|---|---|
| Resolution | Windows per chromosome | More windows give finer breakpoints but cost time and memory. The allowed range and 10-window step come from the registry. |
| Scoring | Metric | `Breadth` uses covered bases, `Count` uses read depth, `Combined` uses both. |
| Scoring | Score | `Paired log-ratio` compares donor and recipient; `Donor only` ignores the recipient and tolerates recipient copy-number changes. |
| Scoring | Donor aggregation | `Max`, `Mean`, or `Sum` across donor components. `Max` is the default. |
| Scoring | Minimum MAPQ | Reads below this mapping quality are excluded. |
| Calibration | FDR | Target false discovery rate for segment thresholds. |
| Calibration | Length-bin floors | One minimum mean score per declared length bin. The bundled registry has five bins. |
| Calibration | Minimum length (Mb) | Calls shorter than this are excluded. |
| Calibration | Merge gap (windows) | Largest gap between positive segments that may be merged. |
| Controls | Calibration controls | Samples used only to estimate the cohort null. Empty pools every sample. |

Masking has no controls. The cohort recurrence cutoff is derived automatically
for multi-sample runs. A single-sample run has no cohort, so the dashboard
shows a warning and runs without a mask; upload a multi-sample BAM to use
recurrence masking.

Labels are **bold** when they match the selected profile and highlighted when
edited. Any edit makes the run **Custom**. **Reset all to defaults** restores
every profile parameter and clears the control selection.

The default floors depend on the registry length bins:
`2.0, 1.5, 1.2, 1.0, 0.5` for the default bins
`5, 10, 25, 50, 100, >100` Mb.

## Run and progress

**Run analysis** is enabled only when preflight is ready and the resolution is
valid for the assembly. The run is synchronous: the R session blocks while it
works. The footer log and an overlay report the stages:

```text
preflight -> index -> windows -> GC -> metrics -> score
          -> mask -> segmentation -> calibration -> assignment
```

The overlay shows the current stage and a progress bar. The log lists the
resolution, metric, score, donor aggregation, calibration controls, every
stage detail, the final call count, and any coverage warnings. When the run
ends, the **Karyotype**, **Calls**, and **Export** tabs are enabled.

Errors are reported with a stage, a message, the file when known, and a
suggested fix. See [Troubleshooting](Troubleshooting).

## View filters

The filter bar above the tabs applies to the karyotype and the Calls table. It
does not rewrite the full call tables in the result bundle.

| Filter | Values |
|---|---|
| Class | Substitution, Addition, Deletion, Complex, Other |
| Status | Confident, Ambiguous, Needs review |
| Copy | Balanced, Gain, Loss, Compound, Neutral |
| Confidence | High, Moderate, Low |
| Passing only | On by default; shows only calls that pass calibration |
| Minimum call width | In Mb; `0` disables the width filter |

Click a chromosome bar in the karyotype to filter to that chromosome group;
click the background to clear the group filter. The selected group is dimmed,
not removed, in other groups.

## Karyotype tab

The karyotype is a vertical, group-aware view of the recipient assembly plus any
donor chromosomes placed by calls. Each chromosome is drawn once.

- **Heatmap** mode colors each window by its score.
- **Calls** mode draws the called segments and the class legend.
- **Hide deletions** removes deleted recipients and splices partial deletion
  intervals out of the remaining bar. Its counter reports omitted segments.
- **Hide unplaced** is on by default. It hides calls that cannot be placed on a
  recipient or added donor bar. Donor-only additions remain visible.
- **Current view** downloads an SVG with the active filters and selected group.
- **Full view** downloads an SVG with every renderable call for the sample.
- **Tooltip help** opens the in-app field guide.

When **Hide unplaced** is off, unplaced calls appear on neutral grey
**Unplaced donor** bars in Calls mode, or zero-coverage bars in Heatmap mode.
The counter reports how many are shown.

Hover a chromosome to open the call card or the chromosome card. The card is
described in detail in [Karyotype Tooltips](Karyotype-Tooltips).

![The karyotype with a call card](images/dashboard-karyotype-tooltip.png)

*A call card on the example data. The header gives the class and status, the
placement block names the recipient and donor intervals, and the evidence and
geometry blocks explain the call.*

## Calls tab

The Calls tab shows only the calls rendered in the current karyotype. It is not a
separate filtered copy of the full call table.

By default it shows passing calls that are placed on a recipient chromosome or
an added donor chromosome:

`Group`, `Class`, `Copy state`, `Status`, `Recipient`, `Donor`, `Placement`,
`Group start`, `Group end`, `Width`, `Pass`.

- **Additional columns** adds diagnostics such as scores, residuals, component
  spread, MAPQ, calibration, assignment, and geometry. Hover a column heading
  for its description.
- Click a heading to sort; Shift-click to sort by several columns; click again
  to clear.
- **Select visible** selects every row in the current rendered set; **Clear**
  clears the selection.
- **Download selected BEDPE** exports the selected rendered calls.
- Turn off **Passing only** to include non-passing calls that are still rendered.
- Unplaced calls appear only when **Hide unplaced** is off. Donor-only additions
  remain visible even with the switch on.

The full, passing, review, and confident tables remain in the result bundle.

![The Calls tab](images/dashboard-calls.png)

*The rendered call table. The note above the table explains that unplaced calls
are not placed on the karyotype.*

## Export tab

The Export tab offers the results bundle and three BEDPE downloads:

| Control | Output |
|---|---|
| Download results bundle (.zip) | Whole run: one folder per sample at the archive root, plus run-wide summaries, calibration, masks, tracks, provenance, `report.html` |
| Download all BEDPE | Every call for the current sample in one BEDPE file |
| Download selected BEDPE | The rows selected in the Calls table |
| Download all samples (BEDPE) | Cohort-only; passing calls with a `sample` column |

The **Sample summary** table reports calls, passing and confident counts,
class breakdowns, widths, scores, masked fraction, and coverage summaries.
Its **Additional columns** picker works like the Calls table.

The results bundle always contains every sample in the run, with one folder
per sample and run-wide results at the top level. The active view filters
affect `karyotype-current.svg`; the full, confident, and actual-view SVGs are
built independently. See [Export Bundle](Export-Bundle).

Repeated downloads with unchanged sample, plot mode, filters, and hide switches
reuse the session's cached ZIP. Change a view setting to generate a new archive.

![The Export tab](images/dashboard-export.png)

*The results bundle controls and the sample summary.*

## Multi-sample BAMs

A BAM with several `@RG SM` samples is one input file but a cohort analysis.

- A **Sample** selector appears above the result tabs as soon as preflight
  knows the sample names.
- The selector drives the karyotype, the Calls table, and the sample-level
  views in the Export tab.
- The results bundle uses the same layout as a single-sample run: one folder
  per sample at the archive root, with cohort summaries, shared calibration,
  masks, tracks, and `run/` metadata alongside them.
- The Export tab also adds a cohort summary table and an all-samples BEDPE
  download.
- Cohort mode uses median polish to remove the shared window effect and each
  sample's library/ploidy offset.
- **Calibration controls** under Advanced restrict the null to selected
  samples. Leave empty to pool every sample.

## Example-data limitations

The bundled example is intentionally small and fixed:

- Balanced profile, 1,000 windows per chromosome.
- A fixed synthetic assembly.
- No user-selected species, resolution, or Advanced values.
- It exercises the interface and the pipeline stages, not production-scale
  performance.

Upload a BAM to unlock the full control set.

# Troubleshooting

Most failures are reported in three places:

1. the **recovery card** in the sidebar;
2. the footer badge (`BAM too large`, `Needs assembly`, `Preflight failed`);
3. the calculation log, including the failing stage and a suggested fix.

The same error taxonomy appears in the recovery card and the server log.

## Error stages

| Stage | Typical class | What it means |
|---|---|---|
| `config` | `MaMaMIAConfigError` | The registry is missing, invalid, or uses an unsupported schema. |
| `BAM` | `MaMaMIABamHeaderError`, `MaMaMIAUnsupportedFormatError`, `MaMaMIAPreflightError` | The file is not a readable coordinate-sorted BAM, or the path is invalid. |
| `assembly` | `MaMaMIAAssemblyMatchError`, `MaMaMIAHeaderMismatchError` | The BAM targets do not match the selected assembly. |
| `index` | `MaMaMIAIndexError` | The CSI index is missing, stale, corrupt, or cannot be written. |
| `windows` | `MaMaMIAWindowError` | A contig is shorter than the requested resolution or the resolution is outside the allowed range. |
| `GC` | `MaMaMIAGcrankError` | A gcrank index is missing or has an unsupported format. |
| `metrics` | `MaMaMIACountError`, `MaMaMIAWindowMetricsError` | Reading or counting alignments failed. |
| `score` | `MaMaMIAScoringError` | Donor and recipient groups do not overlap correctly, or the score cannot be computed. |
| `mask` | `MaMaMIAMaskError` | The cohort score and window grid do not match, or the mask table is incompatible. |
| `segmentation` | `MaMaMIASegmentationError` | There are too few finite windows for CBS. |
| `calibration` | `MaMaMIACalibrationError` | Calibration bins, floors, or control segments are invalid. |
| `limits` | `MaMaMIALimitError` | Too many BAMs or too much total size. |
| `upload` | `MaMaMIBamTooLargeError` | The file exceeds the deployment upload limit. |
| `analysis` | other | An unexpected pipeline failure; check the log and registry defaults. |

## Upload and preflight

### The upload is rejected immediately

Under ShinyProxy, the browser-side check compares the file size with
`server.max_total_bytes`. Slim the BAM with
[bamhusk](https://github.com/alermol/bamhusk):

```sh
husk --drop-seq -@ 8 input.bam output.bam
```

Then upload `output.bam`. If the file is under the limit but ShinyProxy rejects
it, raise the ShinyProxy body limits and `MAMAMIA_MAX_REQUEST_SIZE` together;
see [Deployment](Deployment).

### `PREFLIGHT FAILED` and the footer says `Needs assembly`

The BAM header does not match the selected recipient/donor pair.

- Check the calculation log for missing targets or length mismatches.
- Select the pair that matches the BAM header.
- Add the species and its contigs to the registry if the assembly is new.
- Extra unplaced contigs in the BAM are ignored; missing configured targets are
  an error.

### `BAM file does not exist`, `is a directory`, or `is empty`

The path is invalid, a directory, or zero bytes. Re-select the file.

### `BAM has no @HD header line` or `is not coordinate-sorted`

Sort the BAM:

```sh
samtools sort -@ 8 -o sorted.bam input.bam
samtools index -c sorted.bam
```

Upload `sorted.bam`. MaMaMIA requires `@HD SO:coordinate` and writes a CSI
index if needed.

### `@RG line without a read group ID` or `without a sample ID`

Every `@RG` line must have both `ID` and `SM`, and IDs must be unique. Reheader
the BAM or use a BAM with complete read groups. A BAM with no `@RG` lines at all
is accepted as one sample named after the file.

### `Duplicate sample name`

Two read groups in the uploaded BAM use the same `@RG SM`. Rename one sample
or merge the files intentionally.

### `Too many BAM files` or `Total BAM size exceeds`

The registry's `server.max_bams` or, under ShinyProxy,
`server.max_total_bytes` is lower than the input. The service uploads one file;
raise the limit only for larger BAMs.

### `Could not build a CSI index` / `directory is not writable`

The session temporary directory is not writable or lacks space. Check the
container's `/tmp`, disk space, and permissions. The app stages uploads in
session temp; it never indexes the source upload directory.

### `Unsupported input format` for a SAM or CRAM

Convert to BAM before uploading:

```sh
samtools view -b -o sample.bam sample.sam
samtools sort -@ 8 -o sample.sorted.bam sample.bam
samtools index -c sample.sorted.bam
```

## Configuration and assemblies

### The app opens with a configuration error card

- Check that `MAMAMIA_CONFIG` points at a mounted file.
- Run `Rscript tools/validate-config.R <registry>`.
- Relative paths in the YAML are resolved against the YAML file's directory.
- A registry with an `assemblies:` section is rejected; declare `species` only.
- A version 1 registry is rejected; use version 2.
- At least two species are required.
- The donor and recipient species must be different.

### A new species or index is not visible

- A new index directory under a mounted `/srv/mamamia/gcidx` is visible
  immediately.
- A new or changed `species:` entry requires a fresh process/container. Close
  and reopen the ShinyProxy app.
- Mount the config as a directory, not a single file, so atomic replacement is
  visible.

### `No donor/recipient group could be scored`

No chromosome group contains both a donor and a recipient contig. Check the
`group` fields or the first number in the contig names, and check the Assembly
panel's unpaired list.

### `contig is shorter than the largest allowed window`

Lower `allowed_windows`, or use a longer contig. Every configured contig must
be at least as long as the largest allowed window count.

### `species pair needs two different species`

The recipient and donor selectors point at the same species. Choose a different
donor or recipient.

### `gc_index does not exist`, `no contigs.tsv`, `no manifest.json`

The registry path is wrong, the index is incomplete, or the mount is missing.
Check the path and run `tools/validate-config.R`. The index must contain
`contigs.tsv`, `manifest.json`, `genome.bv`, and `genome.rb`.

### `unsupported gcrank format_version`

Rebuild the index with the supported format version (`0.1.0`) or use an index
built by the matching tool.

## Resolution and runs

### `Resolution must be between ... in steps of 10`

The typed value is outside `allowed_windows` or off the 10-window step. Use the
slider or type an allowed value.

### `Analysis profile uses N windows; this configuration allows ...`

The profile's fixed resolution is not in the registry's `allowed_windows`.
Choose a compatible profile, change the registry, or use Custom with an allowed
resolution.

### `Sample 'X' has zero reads in all analysis windows`

The BAM has no reads passing MAPQ and the exclude flags in the analysis
windows. Check the sample, MAPQ, flags, and reference. The `metrics` stage
reports per-sample totals.

### `No donor/recipient group could be scored` after a successful preflight

The assembly matched, but no group had both sides. Check the component/group
definitions and the unpaired report.

### A run takes a long time

The analysis is synchronous and single-process. High resolution multiplies the
window table. Lower the resolution, reduce the number of samples, or raise the
container CPU/memory budget. ShinyProxy's session and heartbeat limits must
cover the longest run.

### The result disappears after changing a control

Changing the species pair, profile, resolution, or any Advanced value clears
the current result. Re-run the analysis. Returning to a previously analysed
combination restores it from the in-session cache (up to three results).

## Calls and interpretation

### No calls at all

- Make sure **Passing only** is off to see non-passing calls.
- Check the calibration table: the threshold may be above every segment score.
- Check the mask table: a cohort recurrence mask may hide the region. A
  single-sample run is unmasked, so this cannot be the cause there.
- Check coverage and MAPQ; low-coverage samples may need **Sensitive**.
- Check the profile resolution: 100 windows is more sensitive but coarser.
- Check that the donor component is actually present; a multi-component donor
  may need **Complex** or component-isolated scoring.
- A deletion without donor support is still a call, but its class may be
  `deletion` and its confidence low.

### Too many calls

- Start with **Balanced** on normal/high coverage.
- Lower the calibration FDR (more conservative) or raise the floors.
- Raise the minimum MAPQ.
- Cohort recurrence masking is automatic; artifacts recurring across many
  samples are masked without a manual cutoff. Single-sample runs cannot
  calculate a cohort recurrence mask.
- Review `pass`, `class_status`, and `mappability_status` before treating every
  row as a biological event.
- Cross-mapping from wheat-relative donors is a known background source.

### A call is `ambiguous` even with a high donor score

`confidence` is the legacy donor-effect confidence. `class_status` also
depends on class confidence, component consistency, mappability, and
calibration. Read both. See [Results and Calls](Results-and-Calls).

### A call is `cross_group`

The best recipient host is outside the call's chromosome group. Treat it as a
translocation candidate, not a confirmed translocation. Check
`recipient_margin`, `recipient_alternative`, and the donor/recipient groups.

### A call has `no host`

The call has no recipient deletion to anchor placement
(`recipient_assignment = "no_recipient_loss"`). A passing donor-only addition is
still placed on an added donor chromosome and remains visible with Hide
unplaced on. A neutral call with no added-donor placement is unplaced and is
hidden by default.

### `components heterogeneous`

A group-level call may hide a component-specific event. Inspect
`qc/component-evidence.csv` and try **Complex** before treating the group call
as a single event.

### `mappability low`

The BAM-derived high-MAPQ fraction is below 0.5. Treat the call cautiously and
consider a mappability mask or a stricter MAPQ.

## Dashboard and export

### Karyotype or Calls tab stays disabled

Run the analysis first. The tabs enable only when a result exists. If the
example is active, the fixed profile and resolution still require a run.

### The bundled example will not change profile or resolution

The example is fixed to Balanced and 1,000 windows per chromosome. Upload a BAM
to unlock the controls.

### `Run analysis` is disabled

Preflight is not ready, or the resolution is invalid for the selected assembly
or example. Read the message under the button and the footer.

### The result bundle download fails

- Ensure the run finished and a result is loaded.
- The bundle uses `7z` (Debian `7zip`, or `7zz`/`7za`). The production image
  installs it; a custom image may not.
- Check free space in the session temp directory and the download path.
- A partial ZIP is not left behind; the archive is written atomically.
- An unchanged view reuses the session's cached ZIP. Change the sample, mode,
  filters, or hide switches to generate a new archive.

### The Calls table looks empty after filtering

The table lists only calls rendered in the current karyotype. Clear the
class/status/copy/confidence pickers, set minimum width to 0, turn off
**Passing only** for non-passing rendered calls, and turn off **Hide unplaced**
to include calls with no placed position. The group filter is cleared by
clicking the karyotype background.

### The wrong sample is shown

Use the **Sample** selector above the result tabs. It controls the karyotype,
calls, and bundle. The cohort BEDPE includes every sample.

## Deployment

### The container exits immediately

Check `docker logs`. `MAMAMIA_CONFIG` must point at a mounted file. The
entrypoint stops when it is unset or missing.

### uvr reports missing dependencies

The build did not finish `uvr sync --frozen`. Rebuild without a stale layer.

### `Fontconfig error: Cannot load default config file` then a segfault

The image lacks fontconfig configuration or fonts. Install `fontconfig` and
`fonts-dejavu-core` (both are in `deployment/Dockerfile`) and rebuild. The
build-time cairo render and the smoke test catch this before a user does.

### `permission denied` reading indexes

The host mount must be readable by the container user (`mamamia`, UID 1000).
The registry and indexes are mounted read-only by design.

### The app stops during a long run

Raise ShinyProxy `heartbeat-timeout` and the servlet session timeout. The
analysis blocks the R session; there is no in-app cancellation.

### Uploads fail at the proxy

Raise all three limits together:

| Layer | Setting |
|---|---|
| Registry | `server.max_total_bytes` |
| Shiny | `MAMAMIA_MAX_REQUEST_SIZE` in `app.R` |
| ShinyProxy | `spring.servlet.multipart.*` and `server.undertow.max-http-post-size` |

### Browser session cleanup

Uploaded BAMs, staged copies, and CSI indexes are removed when the session ends.
GC index handles are process-wide and are not cleared at session end in a shared
R process. `gcrankClearCache()` is for process shutdown or an explicit admin
action.

## Getting more help

- Read the calculation log first; it names the failing stage.
- Reproduce with the bundled example to separate interface issues from data
  issues.
- Run `Rscript tools/validate-config.R <registry>` for configuration issues.
- Run the container smoke test for image issues:
  `docker run --rm mamamia:0.1.0 uvr run /app/deployment/smoke-test.R`.
- Include the stage, error class, log excerpt, registry shape, and BAM header
  summary in a bug report. Do not attach sensitive BAM data.

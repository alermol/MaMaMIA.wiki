# Inputs and Assemblies

MaMaMIA analyses BAM files. The dashboard accepts one coordinate-sorted BAM per run
and matches its header to a species pair from the assembly registry.

## BAM requirements

| Requirement | Detail |
|---|---|
| Format | BAM only. SAM and CRAM are rejected. |
| Sort order | `@HD SO:coordinate` is required. |
| Index | MaMaMIA uses CSI. An existing valid `.csi` is reused; a stale or missing index is rebuilt with `min_shift = 14`. BAI is never created or accepted. |
| Targets | Every configured donor and recipient contig must be present in `@SQ` with the exact configured length. Extra unplaced contigs are ignored. |
| Read groups | Every `@RG` line needs both `ID` and `SM`; IDs must be unique. Several read groups may share one sample. A BAM with no `@RG` line falls back to one sample named after the file basename without `.bam`. |
| Samples | One BAM may contain several samples. Duplicate sample names across input BAMs are rejected. |
| Size | Under ShinyProxy the default total upload limit is 5 GiB (`server.max_total_bytes`). The browser checks first when a limit is published; the server checks again. A direct container run has no application-level size limit. |

The service accepts one BAM per run. `server.max_bams` remains part of the
registry schema and bounds cohort inputs, but the upload path always submits a
single file.

### How samples are resolved

```text
@RG lines?
  yes -> trim ID and SM
         missing ID or SM  -> error
         duplicate ID      -> error
         unique samples    -> one sample per distinct SM
  no  -> one sample named from the BAM basename
```

The sample name appears in the result, the sample selector, the call table,
and every export. A multi-sample BAM runs in cohort mode; see
[Dashboard Guide](Dashboard-Guide).

### Staging and indexing

Uploads are never indexed in place.

1. The upload is staged into a private per-session directory.
2. The staged BAM is symlinked when the platform supports it and copied
   otherwise.
3. htslib writes the CSI next to the staged copy.
4. The session directory, staged BAM, and CSI are removed when the session
   ends.

The source upload directory is never modified. If the session temporary
directory is not writable or lacks space, indexing fails with an
`MaMaMIAIndexError` and a suggested fix.

### Assembly matching

Preflight parses the header once and compares the selected assembly targets to
`@SQ`:

- missing target -> assembly error naming the contigs;
- length mismatch -> header mismatch error with observed and expected lengths;
- extra targets -> ignored;
- exact match -> `PREFLIGHT OK`.

After upload, the dashboard scores every ordered species pair against the BAM
header and preselects the most specific exact pair. Exact means every recipient
and donor contig is present with the expected length; extra header contigs are
ignored. If both orientations of a pair match, the current donor is kept and
the other species becomes the recipient. A single-species match is used as a
recipient fallback when no complete pair matches.

You can override the auto-detected **Recipient species** and **Donor species**
selectors. If the BAM does not match the chosen pair, the footer badge is
`Needs assembly` and the calculation log lists the missing or mismatched
targets; choose a matching pair or add the species/index to the registry.

### Upload limits and bamhusk

Under ShinyProxy the default limit is 5 GiB. It is enforced by the browser,
the registry (`server.max_total_bytes`), Shiny (`MAMAMIA_MAX_REQUEST_SIZE`),
and ShinyProxy's multipart settings. Raise all layers together if the
deployment accepts larger files.

A direct container run ignores `server.max_total_bytes`, sets
`shiny.maxRequestSize` to `Inf`, and is bounded only by the host's free disk
space.

For BAMs above the limit, slim the file locally with
[bamhusk](https://github.com/alermol/bamhusk) before uploading:

```sh
husk --drop-seq -@ 8 input.bam output.bam
```

bamhusk keeps the fields MaMaMIA reads: FLAG, RNAME, POS, MAPQ, CIGAR,
`@HD`/`@SQ`/`@RG`, and `RG` tags. It removes base qualities, read names,
optional tags other than `RG`, and `@PG`/`@CO` header lines. `--drop-seq` also
removes the read sequence while preserving read length through the CIGAR, so
the analysis is unchanged. Upload `output.bam` through the normal control.

The dashboard shows the same command in the oversized-upload modal and in the
upload-limit help.

## Registry model

The registry is a version 2 YAML file. It declares **species**, not predefined
assemblies. A species has:

- a label and optional description;
- one or more gcrank GC indexes;
- contigs with an `id`, a display `name`, an optional `component`, an optional
  `group`, and an optional `copy_number`;
- an optional `default_component`.

The dashboard asks for a **recipient species** and a **donor species** and
derives an assembly from them. The two species must be different. The
dashboard analyses every component declared for each selected species.

Contig lengths are read from the gcrank index, not from the YAML. Every
configured contig must exist in an index, and every contig must be at least as
long as the largest allowed window count.

See [Configuration Reference](Configuration-Reference) for the full schema.

## Components and copy number

A **component** is an arbitrary contig-set label, not a genome type. Wheat may
use `A`, `B`, and `D`; a donor may use `J`, `St`, and `V`; a single-component
species can omit the label and defaults to `default_component` or `"default"`.

- Recipient homoeologs within a chromosome group are averaged.
- Donor components are combined by the selected profile or Advanced setting:
  `max` (default), `mean`, or `sum`.
- `copy_number` defaults to 2 and is configured per contig. Contigs in the
  same component must agree on the copy number. `0` means the component is
  absent.
- The recipient copy-number vector marks which components are active for
  composition. It is metadata for the comparison, not a measured absolute copy
  number.

A group-level call can hide a component-specific event. When component spreads
are large or more than one donor component is supported, the call is flagged
`components heterogeneous` in the tooltip and `component_status` in the call
table. The per-component evidence is included in the result bundle as
`qc/component-evidence.csv`.

## Chromosome groups and pairing

Contigs are paired by **chromosome group**. The group is the optional `group`
field or the first number in the contig `name`:

```text
1A, 1B, 1D, 1R -> group 1
7A, 7R        -> group 7
```

For each selected species pair, the assembly:

- keeps every contig in the selected components;
- derives representative donor-to-recipient pairs by group;
- lists contigs with no counterpart as **unpaired**;
- scores only groups that contain at least one donor and one recipient contig.

The **Assembly** panel shows the representative pairs, the window count at each
allowed resolution, and any unpaired contigs with the reason. A group may have
several recipient homoeologs; the representative pair is for display, while
scoring uses the whole group.

## Registry lifecycle

The registry is read and validated once per R process.

- A new gcrank index directory under a mounted `/srv/mamamia/gcidx` becomes
  visible to running containers immediately.
- A new or changed `species:` entry is **not** seen by an already-running
  process. Start a fresh app container after changing `assemblies.yml`.
- Mount the config as a directory, not a single file, so atomic replacement
  works.
- Validate a production registry and all of its index payload files with
  `tools/validate-config.R`.

More deployment detail is in [Deployment](Deployment).

## Bundled example data

The dashboard ships a small synthetic example with a complete pre-computed
result. It:

- needs no BAM upload or server-side BAM directory;
- replays the normal pipeline stages;
- uses a fixed Balanced profile and 1,000 windows per chromosome;
- exercises substitutions, additions, deletions, complex calls, deleted
  recipient chromosomes, added donor chromosomes, and the Hide controls;
- draws one bar per configured chromosome, not one per copy.

It is a tour and interface fixture, not a production benchmark.

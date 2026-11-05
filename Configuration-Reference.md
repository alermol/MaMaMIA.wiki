# Configuration Reference

MaMaMIA reads a version 2 YAML **species registry**. The registry is
read-only at run time. It declares species, contigs, components, GC indexes,
and server/default settings; it does **not** declare assemblies. An assembly is
derived from the recipient and donor species selected at run time.

A minimal registry:

```yaml
version: 2

defaults:
  windows_per_chromosome: 1000
  allowed_windows: [100, 1000, 5000]
  mapq: 20
  exclude_flags: 1796

server:
  max_bams: 1
  max_total_bytes: 5368709120

species:
  triticum_aestivum:
    label: "Triticum aestivum CS T2T"
    description: "Hexaploid wheat reference"
    default_component: A
    gc_indexes:
      - /srv/mamamia/gcidx/cs_t2t/index.gcrank
    contigs:
      - {id: CP155614.1, name: 1A, component: A}
      - {id: CP155613.1, name: 1B, component: B}
      - {id: CP155612.1, name: 1D, component: D}

  secale_cereale:
    label: "Secale cereale (rye)"
    default_component: R
    gc_indexes:
      - /srv/mamamia/gcidx/se_cereale/index.gcrank
    contigs:
      - {id: OZ284382.1, name: 1R}
```

The complete example is `inst/config/assemblies.example.yml` in the repository.

## Top level

| Key | Required | Meaning |
|---|---|---|
| `version` | Yes | Must be the integer `2`. Version 1 is rejected. |
| `defaults` | No | Pipeline defaults; see below. |
| `server` | No | Upload and input limits. |
| `species` | Yes | Named species mapping; at least two entries. |
| `assemblies` | No | **Rejected.** Assemblies are derived at run time. |

Unknown top-level keys are rejected. The configuration must define at least two
distinct species because donor and recipient must differ.

## `defaults`

| Key | Default | Meaning |
|---|---|---|
| `windows_per_chromosome` | `1000` | Default windows per contig. Must be within `allowed_windows` on the 10-window step. |
| `allowed_windows` | `[100, 1000, 5000]` | Slider ticks and validation range. Positive, unique integers. |
| `mapq` | `20` | Minimum mapping quality for a read to count. |
| `exclude_flags` | `1796` | SAM flag bitmask excluded from counting. The default is unmapped (4) + secondary (256) + QC fail (512) + duplicate (1024). |
| `gc_mmap` | `true` | Memory-map gcrank indexes. |
| `gc_validate_crc` | `false` | Validate gcrank CRC sidecars while reading. Slower. |
| `metric` | `breadth` | `breadth`, `count`, or `combined`. Used when no profile overrides it. |
| `score` | `paired_log_ratio` | `paired_log_ratio` or `donor_only`. |
| `donor_aggregation` | `max` | `max`, `mean`, or `sum`. |
| `recipient_aggregation` | `mean` | Only `mean` is supported. |
| `mask` | see below | Mask defaults. |
| `calibration` | see below | Calibration defaults. |

If `allowed_windows` is set but `windows_per_chromosome` is omitted, MaMaMIA
chooses the aligned value nearest 1,000.

The dashboard's named profiles override `metric`, `score`, and
`donor_aggregation`. The registry values are used for Custom runs and as the
fallback.

### `defaults.mask`

| Key | Default | Meaning |
|---|---|---|
| `panel` | `null` | Path to a panel mask table built on the same window grid. |
| `blacklist` | `null` | Path to a BED blacklist in contig coordinates. |
| `physical_fallback_mb` | `1` | Terminal megabases masked at both contig ends when no other mask applies. Capped at 10% of a short contig. |
| `recurrence_threshold` | `0.4` | Fraction of cohort samples that must mask a window before it becomes a recurrence mask. In cohorts smaller than 10, the effective threshold is raised so a unique event is not masked. |

### `defaults.calibration`

| Key | Default | Meaning |
|---|---|---|
| `length_bins_mb` | `[5, 10, 25, 50, 100, Inf]` | Increasing length-bin breaks in Mb. The last value **must** be `Inf`. |
| `fdr` | `0.01` | Target false discovery rate for the empirical threshold. |
| `single_sample_floors` | `[2.0, 1.5, 1.2, 1.0, 0.5]` | Minimum thresholds per bin for single-sample mode. One value is recycled across bins. |

The dashboard's profiles replace the floors with their own values and keep the
registry bins and FDR. A call passes when its mean score exceeds the calibrated
threshold for its mode and length bin.

## `server`

| Key | Default | Meaning |
|---|---|---|
| `max_bams` | `1` | Maximum BAM files in one programmatic analysis. The dashboard uploads one file. |
| `max_total_bytes` | `5368709120` (5 GiB) | Total input size limit. Also drives the browser-side upload check. |

When raising the upload limit, raise the Shiny option, ShinyProxy multipart
limits, and the reverse-proxy body limit together. See [Deployment](Deployment).

## `species`

Each species is a named mapping:

| Key | Required | Meaning |
|---|---|---|
| `label` | Yes | Display label in the selectors. |
| `description` | No | Free text shown in the assembly summary. |
| `default_component` | No | Component used by API calls that do not name one. The dashboard always analyses every component. |
| `gc_indexes` | Yes | One or more gcrank index directories. |
| `contigs` | Yes | At least one contig mapping. |

### Contigs

| Field | Required | Meaning |
|---|---|---|
| `id` | Yes | Contig identifier in the BAM `@SQ` and gcrank `contigs.tsv`. |
| `name` | No | Display name; defaults to `id`. |
| `component` | No | Copy-set label. Defaults to `default_component`, the single explicit component, or `"default"`. |
| `group` | No | Chromosome group. Defaults to the first number in `name`. |
| `copy_number` | No | Relative copy number, default `2`; `0` means absent. |
| `length` | No | Accepted for schema compatibility but overwritten from the gcrank index. Do not rely on it. |

Rules enforced during validation:

- A species must have at least one contig.
- Contig IDs are unique within a species.
- Every contig ID must exist in one of the species' gcrank indexes.
- A component's contigs must agree on `copy_number`.
- A component may not contain two contigs with the same chromosome group.
- A contig must be at least as long as the largest `allowed_windows` value.
- Contig lengths must be below 2^31 bp (32-bit positions).
- `default_component`, when present, must be one of the declared components.

### Components

A component is a contig-set label, not a species or genome type. Typical
examples are wheat `A`, `B`, `D` and a donor's `J`, `St`, `V`. A
single-component species can omit the labels entirely.

- Recipient components are averaged within a group.
- Donor components are combined by `donor_aggregation` (`max` by default).
- `copy_number` describes the relative dosage used by the dosage estimate.
- Component-specific evidence is written to the result bundle.

### Chromosome groups

The group is the optional `group` field or the first number in `name`
(`1A`, `1B`, `1D`, `1R` all become group `1`). Only groups with at least one
donor and one recipient contig are scored. Unpaired contigs are reported in the
Assembly panel but do not enter a group comparison.

### Species pairs

The dashboard and `resolveSpeciesAssembly()` require two **different** species.
The same species cannot be both recipient and donor.

The resulting assembly key is built from the recipient species, recipient
components, donor species, and donor components. You can override the key,
label, and description through the API.

## gcrank indexes

Each `gc_indexes` entry must be a directory containing:

| File | Required | Purpose |
|---|---|---|
| `contigs.tsv` | Yes | Three columns: contig id, length, cumulative offset. |
| `manifest.json` | Yes | `format_version` and source metadata. |
| `genome.bv` | Yes | Packed GC bit vector. |
| `genome.rb` | Yes | Rank/select index. |
| `*.crc32` | No | CRC sidecars checked when `gc_validate_crc` is true. |
| `valid.bv`, `valid.rb` | No | Optional validity payload in some indexes. |

MaMaMIA accepts gcrank format version `0.1.0`. Validation checks:

- `format_version` is present and supported;
- `source.total_bases` equals the sum of `contigs.tsv` lengths;
- `source.num_contigs` equals the number of rows;
- contig offsets are the cumulative lengths of preceding contigs;
- lengths are positive integers and IDs are unique.

Build an index from a FASTA with:

```sh
tools/build-gcrank-index.sh genome.fasta /srv/mamamia/gcidx/species/index.gcrank
```

Relative `gc_indexes` paths are resolved against the directory containing the
YAML file.

## Validation

Validate the exact file that will be mounted:

```sh
Rscript tools/validate-config.R /srv/mamamia/config/assemblies.yml
```

The script runs the same `readMaMaMIAConfig()` validation as startup, then
checks the gcrank payload files and resolves every ordered species pair. It
exits non-zero on the first problem. Do not deploy a registry that only works
on the recipient side; every contig that can pair with a homoeolog must be
present in an index.

## Registry lifecycle

- The registry is read and validated once per R process.
- A new index directory under a mounted `/srv/mamamia/gcidx` is visible to
  running containers immediately.
- A new or changed `species:` entry requires a fresh app process/container.
- Mount the config as a directory rather than a single file so atomic
  replacement works.
- The dashboard renders a configuration error card instead of crashing when
  the registry is missing or invalid.

See [Deployment](Deployment) for the production mount layout.

# MaMaMIA

**Max Mapping for Meticulous Introgression Analysis**

MaMaMIA is an interactive dashboard for detecting interspecific introgressions
from Genotyping-by-Sequencing (GBS) mapping data. Upload a coordinate-sorted
BAM, choose a recipient and a donor species, run the analysis, and explore the
results as an interactive karyotype, a sortable call table, and a downloadable
result bundle.

The method is ploidy-agnostic. A donor and a recipient may each contribute any
number of components, and homoeologs are compared within chromosome groups.

![MaMaMIA dashboard showing the interactive karyotype](images/dashboard-overview.png)

*The Karyotype tab after a run on the bundled example data. The sidebar keeps
the input, analysis profile, assembly, and advanced controls together; the
result tabs expose the karyotype, calls, and exports.*

## What MaMaMIA does

- **Reads one BAM per run.** Multi-sample BAMs are read through their `@RG SM`
  tags.
- **Pairs species at run time.** The registry declares role-free species; the
  dashboard asks for a recipient and a donor and pairs their contigs by
  chromosome group.
- **Scores breadth and depth.** Exact-N windows, GC correction, paired
  donor/recipient log-ratios, optional donor-only scoring, and per-component
  aggregation support diploid through hexaploid designs.
- **Calls and places events.** CBS segmentation, length-stratified empirical
  calibration, class assignment, recipient placement, and relative dosage
  estimates produce a reviewable call set.
- **Explains every call.** The karyotype tooltip reports class, status,
  placement, evidence, confidence, geometry, and dosage; the call table exposes
  every diagnostic field.
- **Exports a reproducible bundle.** One ZIP contains call tables, BEDPE and
  BED tracks, karyotype SVGs, QC plots, calibration tables, provenance, and a
  self-contained HTML report.

## Documentation map

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Open the dashboard, run the example, upload a BAM, or start locally with Docker or R. |
| [Dashboard Guide](Dashboard-Guide) | Every sidebar control, filter, tab, download, and multi-sample behaviour. |
| [Inputs and Assemblies](Inputs-and-Assemblies) | BAM requirements, `@RG` handling, indexing, upload limits, bamhusk, registry structure, components, and pairing. |
| [Analysis Profiles](Analysis-Profiles) | Balanced, Sensitive, CNV robust, Complex, and Custom settings. |
| [Configuration Reference](Configuration-Reference) | Complete version 2 YAML schema, defaults, validation rules, and gcrank indexes. |
| [Method](Method) | Windows, GC correction, scoring, masks, CBS, calibration, classification, and placement. |
| [Results and Calls](Results-and-Calls) | Result tables and how to read class, status, copy state, placement, and confidence. |
| [Call Fields](Call-Fields) | Every call column, its bundle name, and its meaning. |
| [Karyotype](Karyotype) | Heatmap and calls modes, deleted and added chromosomes, filters, and SVG export. |
| [Karyotype Tooltips](Karyotype-Tooltips) | The complete call-card and chromosome-card field guide. |
| [Export Bundle](Export-Bundle) | Single-sample and cohort ZIP layouts, every file, formats, and conventions. |
| [Deployment](Deployment) | Production image, ShinyProxy, reverse proxy, mounts, limits, and security. |
| [Programmatic Use](Programmatic-Use) | The R API for registries, preflight, pipeline primitives, profiles, and the dashboard. |
| [Validation](Validation) | Real-data evidence, benchmark conditions, and limitations. |
| [Troubleshooting](Troubleshooting) | Error stages, common failures, and fixes. |
| [Development](Development) | Repository layout, module map, tests, fixtures, and release checks. |
| [Glossary](Glossary) | Terms used throughout the documentation. |

## At a glance

| Item | Value |
|---|---|
| Version | 0.1.0 |
| License | GPL (>= 3) |
| Input | One coordinate-sorted BAM per run; multi-sample BAMs are one file |
| Default upload limit | 5 GiB, configurable with `server.max_total_bytes` |
| Assemblies | Species registry version 2 with gcrank GC indexes |
| Dashboard | Shiny app with Karyotype, Calls, and Export tabs |
| R requirement | R >= 4.6.0, C++23 |
| Deployment | Docker image and ShinyProxy runbook |

## Source and release notes

- Repository: <https://github.com/alermol/MaMaMIA>
- README: <https://github.com/alermol/MaMaMIA/blob/main/README.md>
- Release notes: <https://github.com/alermol/MaMaMIA/blob/main/NEWS.md>
- Issues: <https://github.com/alermol/MaMaMIA/issues>
- bamhusk (BAM slimming): <https://github.com/alermol/bamhusk>

Screenshots in this wiki were captured from the dashboard. Result screens use
the bundled example data; the start and BAM-ready screens show the empty and
preflight states.

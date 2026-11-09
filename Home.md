# MaMaMIA

**Max Mapping for Meticulous Introgression Analysis**

MaMaMIA is a self-hosted Shiny web service for detecting interspecific
introgressions from Genotyping-by-Sequencing (GBS) mapping data. Upload a
coordinate-sorted BAM, choose a recipient and a donor species, run the analysis,
and explore the results as an interactive karyotype, a sortable call table, and
a downloadable result bundle. It is deployed as a Docker image under ShinyProxy
or as a standalone container.

The method is ploidy-agnostic. A donor and a recipient may each contribute any
number of components, and homoeologs are compared within chromosome groups.

![MaMaMIA dashboard showing the interactive karyotype](images/dashboard-overview.png)

*The Karyotype tab after a run on the bundled example data. One bar is drawn
per chromosome; the sidebar keeps input, profile, assembly, and advanced
controls together. Hide deletions and Hide unplaced sit beside the plot mode.*

## What MaMaMIA does

MaMaMIA reads one BAM per run. A multi-sample BAM is still one file; the samples
come from its `@RG SM` tags. The registry lists species without fixed roles, and
the dashboard asks which side is the recipient and which is the donor. Contigs
are paired by chromosome group, so the same registry can handle diploid through
hexaploid designs.

The scoring path uses exact-N windows, GC correction, and paired donor/recipient
log-ratios. Donor-only scoring is available when recipient depth is unstable.
CBS segmentation, length-stratified calibration, class assignment, and recipient
placement turn the score profile into a call set.

The karyotype draws one bar per chromosome. Deleted recipients, added donors, and
neutral unplaced donors have separate states. Hide deletions and Hide unplaced
control the current view, and the Calls table follows what the karyotype
actually renders.

The result bundle contains the call tables, BEDPE and BED tracks,
current/full/confident/actual karyotype SVGs, QC plots, calibration tables,
provenance, and a self-contained HTML report.

## Documentation map

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Open the dashboard, run the example, upload a BAM, or start a local container. |
| [Dashboard Guide](Dashboard-Guide) | Every sidebar control, filter, tab, download, and multi-sample behaviour. |
| [Inputs and Assemblies](Inputs-and-Assemblies) | BAM requirements, `@RG` handling, indexing, upload limits, bamhusk, registry structure, components, and pairing. |
| [Analysis Profiles](Analysis-Profiles) | Balanced, Sensitive, CNV robust, Complex, and Custom settings. |
| [Configuration Reference](Configuration-Reference) | Complete version 2 YAML schema, defaults, validation rules, and gcrank indexes. |
| [Method](Method) | Windows, GC correction, scoring, masks, CBS, calibration, classification, and placement. |
| [Results and Calls](Results-and-Calls) | Result tables and how to read class, status, copy state, placement, and confidence. |
| [Call Fields](Call-Fields) | Every call column, its bundle name, and its meaning. |
| [Karyotype](Karyotype) | Heatmap and calls modes, deleted and added chromosomes, filters, and SVG export. |
| [Karyotype Tooltips](Karyotype-Tooltips) | The complete call-card and chromosome-card field guide. |
| [Export Bundle](Export-Bundle) | The `mamamia-results.zip` layout, every file, formats, and conventions. |
| [Deployment](Deployment) | Production image, ShinyProxy, direct port, mounts, limits, and security. |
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
| Upload limit | 5 GiB under ShinyProxy; none in a direct container |
| Assemblies | Species registry version 2 with gcrank GC indexes |
| Dashboard | Shiny app with Karyotype, Calls, and Export tabs |
| Runtime | R >= 4.6.0, C++23 |
| Deployment | Docker image, ShinyProxy, or direct container on port 3838 |

## Source and release notes

- Repository: <https://github.com/alermol/MaMaMIA>
- README: <https://github.com/alermol/MaMaMIA/blob/main/README.md>
- Issues: <https://github.com/alermol/MaMaMIA/issues>
- bamhusk (BAM slimming): <https://github.com/alermol/bamhusk>

Screenshots in this wiki were captured from the dashboard using the bundled
example data. The start screen shows the empty state; the ready screen shows the
preflight state before the run.

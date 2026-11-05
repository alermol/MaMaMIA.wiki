# Getting Started

MaMaMIA is a Shiny dashboard. You can use an instance provided by your
deployment, run the production Docker image, or run the package from source.

| Route | Best for | What you need |
|---|---|---|
| Hosted dashboard | Most users | A browser and a BAM file |
| Docker image | Reproducible local or server use | Docker, an assembly registry, and gcrank indexes |
| Source checkout | Development and custom analysis | R 4.6.1, a C++23 compiler, and the package dependencies |

The dashboard accepts one BAM per run. A BAM containing several samples is
still one file; MaMaMIA reads the samples from the `@RG SM` tags.

![The dashboard before a run](images/dashboard-start.png)

*The initial state. Upload a BAM or choose **Example data**, then complete the
sidebar setup.*

## Hosted dashboard

1. Open the MaMaMIA URL provided by your deployment.
2. Choose **Example data** to take the tour without uploading a BAM, or drag a
   coordinate-sorted `.bam` onto the upload control.
3. Wait for **Preflight OK** in the footer. The BAM header is matched to the
   configured assemblies, the exact species pair is preselected, and a CSI
   index is created in session storage.
4. Open the **Assembly** panel. Confirm the auto-detected **recipient species**
   and **donor species**, or change them if the BAM uses a different reference.
   The assembly summary previews the paired contigs and the window count at
   each allowed resolution.
5. Keep the **Balanced** profile for a first run, or open **Advanced** to change
   resolution, scoring, masking, or calibration.
6. Press **Run analysis**. The footer log and the progress overlay report each
   pipeline stage.
7. Explore the **Karyotype** and **Calls** tabs. Use **Export** for the result
   bundle.

The footer shows one of:

| Badge | Meaning |
|---|---|
| `WAITING` | No BAM or example data is selected. |
| `PREFLIGHT OK` | The BAM matches the selected assembly and is ready to run. |
| `BAM too large` | The file exceeds the upload limit; slim it with bamhusk. |
| `Needs assembly` | The BAM header does not match the selected species pair. |
| `Preflight failed` | See the calculation log and the recovery card in the sidebar. |

## Example data tour

The **Example data** button loads a pre-computed result and replays the normal
pipeline stages. It needs no BAM mount and no server-side data directory.

- The profile is fixed to **Balanced** and the resolution is fixed at 1,000
  windows per chromosome.
- The example shows substitutions, additions, deletions, complex calls, added
  donor chromosomes, and deleted recipient chromosomes across eight chromosome
  groups.
- Press **Clear example data** to return to the upload state.

Use the example to learn the interface before working with real data.

## Docker quick start

Build the production image from the repository root:

```sh
docker build -f deployment/Dockerfile -t mamamia:0.1.0 .
```

Run it with the bundled demo registry:

```sh
docker run --rm -p 3838:3838 \
  -e MAMAMIA_CONFIG=/srv/mamamia/config/assemblies.yml \
  -v "$PWD/inst/extdata/bam-demo:/srv/mamamia/config:ro" \
  mamamia:0.1.0
```

Open <http://127.0.0.1:3838/>. The image contains the bundled example data, so
the **Example data** button works without a BAM. The demo registry and its
gcrank index are mounted from `inst/extdata/bam-demo`; production deployments
mount their own registry and indexes under `/srv/mamamia`.

The same image can be started without ShinyProxy. ShinyProxy is only needed for
the proxied multi-user deployment described in [Deployment](Deployment).

## Run from source

The repository pins R 4.6.1 and the full dependency set with `uvr`. From the
repository root:

```sh
uvr sync --frozen
uvr activate --write-shim
. .uvr/activate
R CMD INSTALL .
```

Then start the dashboard against the bundled example registry:

```sh
Rscript -e 'MaMaMIA::runMaMaMIA(
  config = system.file("extdata", "example", "assemblies.yml",
                       package = "MaMaMIA")
)'
```

To use the small synthetic BAM instead, point at the demo registry and upload
`demo.bam` from the installed `extdata/bam-demo` directory:

```sh
Rscript -e 'MaMaMIA::runMaMaMIA(
  config = system.file("extdata", "bam-demo", "assemblies.yml",
                       package = "MaMaMIA")
)'
```

If you do not use `uvr`, install the packages listed under `Imports` and the
dashboard packages listed under `Suggests` (`shiny`, `bslib`, `DT`,
`htmlwidgets`, `shinyWidgets`, `gridlayout`) before `R CMD INSTALL .`. The
package requires R >= 4.6.0 and a C++23 compiler; `Rhtslib` supplies htslib.

![A BAM after preflight](images/dashboard-bam-loaded.png)

*After a successful upload, the footer reports `PREFLIGHT OK` and the Analysis,
Assembly, and Advanced panels become available.*

## First real BAM checklist

- The file is BAM, not SAM or CRAM.
- The header has `@HD SO:coordinate`.
- Every configured target contig is present in `@SQ` with the expected length.
  Extra unplaced contigs are ignored.
- Read groups have unique `@RG ID` values and an `SM` sample tag. A BAM with no
  read groups falls back to one sample named after the file.
- The file is within the deployment upload limit. Use
  [bamhusk](https://github.com/alermol/bamhusk) locally if it is not.
- The selected recipient and donor species are different.

## Where to go next

- [Dashboard Guide](Dashboard-Guide) for the full interface.
- [Inputs and Assemblies](Inputs-and-Assemblies) for BAM and registry details.
- [Analysis Profiles](Analysis-Profiles) to choose a preset.
- [Export Bundle](Export-Bundle) to understand the downloaded files.
- [Troubleshooting](Troubleshooting) if preflight or a run fails.

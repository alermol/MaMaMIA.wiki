# Getting Started

MaMaMIA is a self-hosted Shiny web service. You can use an instance provided
by your deployment, run the production Docker image, or run the source checkout
for development.

| Route | Best for | What you need |
|---|---|---|
| Hosted dashboard | Most users | A browser and a BAM file |
| Docker image | Reproducible local or server use | Docker, an assembly registry, and gcrank indexes |
| Source checkout | Development only | R 4.6.1, a C++23 compiler, and the pinned dependency set |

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
   resolution, scoring, and calibration.
6. Press **Run analysis**. The footer log and the progress overlay report each
   pipeline stage.
7. Explore the **Karyotype** and **Calls** tabs. Use **Export** for the result
   bundle.

The footer shows one of:

| Badge | Meaning |
|---|---|
| `WAITING` | No BAM or example data is selected. |
| `PREFLIGHT OK` | The BAM matches the selected assembly and is ready to run. |
| `BAM too large` | The file exceeds the ShinyProxy upload limit; slim it with bamhusk. |
| `Needs assembly` | The BAM header does not match the selected species pair. |
| `Preflight failed` | See the calculation log and the recovery card in the sidebar. |

## Example data tour

The **Example data** button loads a pre-computed result and replays the normal
pipeline stages. It needs no BAM mount and no server-side data directory.

- The profile is fixed to **Balanced** and the resolution is fixed at 1,000
  windows per chromosome.
- The example shows substitutions, additions, deletions, complex calls, added
  donor chromosomes, deleted recipient chromosomes, and the Hide controls
  across eight chromosome groups. Each configured chromosome is one bar.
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
  -v "$PWD/data/bam-demo:/srv/mamamia/config:ro" \
  mamamia:0.1.0
```

Open <http://127.0.0.1:3838/>. The image contains the bundled example data, so
the **Example data** button works without a BAM. The demo registry and its
gcrank index are mounted from `data/bam-demo`; production deployments mount
their own registry and indexes under `/srv/mamamia`.

The same image can be started without ShinyProxy. ShinyProxy is only needed for
the multi-user deployment described in [Deployment](Deployment). A direct
container run has no application-level BAM size cap: the registry
`server.max_total_bytes` is ignored and `shiny.maxRequestSize` is `Inf`, so
uploads are bounded only by the host's free disk space.

## Run from source

The source checkout is for development. `app.R` sources the application modules
and loads the compiled native library.

From the repository root:

```sh
uvr sync --frozen
uvr activate --write-shim
. .uvr/activate
Rscript tools/build-native.R
```

Start the dashboard against the bundled demo registry:

```sh
MAMAMIA_CONFIG=$PWD/data/bam-demo/assemblies.yml \
  Rscript -e 'shiny::runApp(".", host = "127.0.0.1", port = 3838)'
```

Open <http://127.0.0.1:3838/> and upload `data/bam-demo/demo.bam`, or press
**Example data** to use the pre-computed result. For the example result, set
`MAMAMIA_CONFIG=$PWD/data/example/assemblies.yml` instead.

The source checkout requires R >= 4.6.0, a C++23 compiler, and `Rhtslib` for
htslib. `uvr sync` installs the exact pinned set from `uvr.lock`; run
`Rscript tests/run-tests.R` to verify the checkout.

![Example data after preflight](images/dashboard-bam-loaded.png)

*After the bundled example loads, the footer reports `PREFLIGHT OK` and the
Analysis, Assembly, and Advanced panels become available. A BAM upload uses the
same ready state.*

## First real BAM checklist

- The file is BAM, not SAM or CRAM.
- The header has `@HD SO:coordinate`.
- Every configured target contig is present in `@SQ` with the expected length.
  Extra unplaced contigs are ignored.
- Read groups have unique `@RG ID` values and an `SM` sample tag. A BAM with no
  read groups falls back to one sample named after the file.
- Under ShinyProxy, the file is within the deployment upload limit. Use
  [bamhusk](https://github.com/alermol/bamhusk) locally if it is not.
- The selected recipient and donor species are different.

## Where to go next

- [Dashboard Guide](Dashboard-Guide) for the full interface.
- [Inputs and Assemblies](Inputs-and-Assemblies) for BAM and registry details.
- [Analysis Profiles](Analysis-Profiles) to choose a preset.
- [Export Bundle](Export-Bundle) to understand the downloaded files.
- [Troubleshooting](Troubleshooting) if preflight or a run fails.

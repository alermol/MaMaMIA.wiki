# Glossary

| Term | Meaning |
|---|---|
| **Addition** | A call with donor gain and no matching recipient loss. |
| **Added donor** | A donor chromosome drawn beside its recipient group because a passing addition or substitution places donor material there. |
| **Assembly** | A derived donor/recipient pair built from two species and their selected components. |
| **BAM** | Binary Alignment/Map file. MaMaMIA accepts coordinate-sorted BAM only. |
| **BEDPE** | A paired-interval tabular format. MaMaMIA writes one donor interval and one recipient interval per call. |
| **Breadth** | The fraction of a window covered by aligned bases. |
| **CBS** | Circular binary segmentation, used on the score profile. |
| **Calibration** | Length-stratified empirical thresholds that decide whether a segment passes. |
| **Call** | A segmented candidate introgression with coordinates, class, placement, and evidence. |
| **Chromosome group** | Homology group used to pair donor and recipient contigs, for example group 7 contains 7A, 7B, 7D, and 7R. |
| **Component** | A contig-set label such as A, B, D, J, St, V, or R. Not a species or genome type. |
| **Confidence** | The legacy donor-effect confidence. See `class_confidence` and `class_status` for the class-level fields. |
| **Deleted recipient** | A recipient chromosome with no coverage, drawn dashed unless Hide deletions removes it. |
| **Copy number** | Configured relative copy count for a component; default 2. `0` marks an absent component and excludes it from active recipient composition. |
| **CSI** | Coordinate-sorted index used by htslib. MaMaMIA builds and accepts CSI, not BAI. |
| **Donor** | The species or component expected to contribute the introgression. Chosen at run time. |
| **FDR** | False discovery rate target used by calibration. |
| **gcrank** | The GC index format used for per-window reference GC. |
| **GBS** | Genotyping-by-Sequencing. |
| **Homoeolog** | A chromosome or contig from a related genome that pairs with another by chromosome group. |
| **Introgression** | Transfer of donor chromatin into a recipient genome. |
| **Lambda** | A depth scale derived from breadth (`-log(1 - breadth)`) or counts (`count * read_length / length`). |
| **MAPQ** | Mapping quality. Reads below the configured threshold are excluded. |
| **Mask** | A window excluded from scoring and segmentation. The only source is cohort recurrence; single-sample runs are unmasked. |
| **Median polish** | A robust two-way median decomposition used to remove shared window and sample effects in cohort mode. |
| **Metric** | The depth measure used by the score: breadth, count, or combined. |
| **Ploidy-agnostic** | The method does not assume a fixed ploidy; components and copy numbers are configured. |
| **Profile** | A named preset for resolution, metric, score, aggregation, masking, and calibration. |
| **Recipient** | The species into which introgression is mapped. Chosen at run time. |
| **Registry** | The version 2 YAML file declaring species, contigs, components, and GC indexes. |
| **Score** | The paired donor/recipient log-ratio, or the donor-only log depth. |
| **Segment** | A contiguous run of windows produced by CBS, before calibration and classification. |
| **Substitution** | Donor gain with recipient loss and a balanced total depth. |
| **Target** | A contig configured in the assembly and expected in the BAM header. |
| **Unplaced call** | A call that cannot be drawn on a recipient chromosome or an added donor bar. Hidden by default; neutral unplaced bars appear when Hide unplaced is off. |
| **Window** | An exact-N slice of a contig used as the unit of measurement and scoring. |
| **ZIP bundle** | The result archive with one folder per sample plus run-wide tables, images, QC, tracks, provenance, and report. |

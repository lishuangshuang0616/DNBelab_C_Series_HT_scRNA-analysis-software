# Pipeline Overview

Choose a workflow based on your assay and sequencing design.

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA Pipeline</span>
<span class="qs-card-desc">cDNA/oligo QC → Alignment & UMI counting → Cell calling → Clustering & report</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="scATAC.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC Pipeline</span>
<span class="qs-card-desc">Fragment processing → Bead merging → Peak calling & matrix → Cell QC & clustering</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">V(D)J Pipeline</span>
<span class="qs-card-desc">QC → De novo assembly → Annotation & filtering → Clonotypes & report</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi-omics Pipeline</span>
<span class="qs-card-desc">CSV configuration → Modality dispatch → Result archiving → Combined report</span>
<span class="qs-card-cmd">dnbc4tools multi run</span>
</a>
<a class="qs-card mod-c6" href="c6.en.md">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Multiplexed Pipeline</span>
<span class="qs-card-desc">Shared library → Sample Barcode demultiplexing → Per-sample delivery (optional CRISPR)</span>
<span class="qs-card-cmd">multi run + [samples]</span>
</a>
</div>

## Workflow Selection

- **Independent Single-Omics**: Run the respective pipeline directly (`scRNA`, `scATAC`, or `scVDJ`). VDJ accepts an optional RNA `singlecell.csv` for bead mapping and cell filtering; omitting `--beadstrans` automatically enables `keep_all_cells`.
- **Multi-omics (Multi)**: When RNA, ATAC, or VDJ data are generated for the same batch, use a single CSV file to orchestrate modules and generate combined reports.
- **C6 Multiplexed RNA (& CRISPR)**: For pooled libraries with Sample Barcodes, configure `[samples]` (default `read_order,R2R1`) to automate demultiplexing and per-sample deliverables; add `[crispr]` when pairing with a C6 CRISPR guide capture library for protospacer calling and sSeq perturbation DE.

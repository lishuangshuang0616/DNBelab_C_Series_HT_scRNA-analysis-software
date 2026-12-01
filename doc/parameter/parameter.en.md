# Parameter Overview

Find commands, configuration specifications, and default parameter settings by module. Each module documentation page provides complete parameter quick references, detailed options, and full CLI help.

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA Parameters</span>
<span class="qs-card-desc">Single-cell RNA (3' / 5') profiling, reference building, and batch scripts</span>
<span class="qs-card-cmd">rna run / mkref / multi</span>
</a>
<a class="qs-card mod-atac" href="scATAC.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC Parameters</span>
<span class="qs-card-desc">Chromatin accessibility analysis, Chromap index building, and batch scripts</span>
<span class="qs-card-cmd">atac run / mkref / multi</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">VDJ Parameters</span>
<span class="qs-card-desc">Full-length TCR/BCR immune repertoire assembly and clonotype profiling</span>
<span class="qs-card-cmd">vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi Parameters</span>
<span class="qs-card-desc">Simultaneous multi-modal analysis (RNA + ATAC + VDJ) and combined report</span>
<span class="qs-card-cmd">multi run (sectioned CSV)</span>
</a>
<a class="qs-card mod-c6" href="c6.en.md">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Parameters</span>
<span class="qs-card-desc">Sample Barcode demultiplexing, per-sample calling, and optional [crispr]</span>
<span class="qs-card-cmd">multi run ([samples])</span>
</a>
<a class="qs-card mod-tools" href="tools.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Tools</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Tools</span>
<span class="qs-card-desc">GTF processing, BAM-to-FASTQ, chromosome splitting, FASTQ slicing, and pairing check</span>
<span class="qs-card-cmd">mkgtf / bam2fastq / fqsubC4</span>
</a>
</div>

## Entry Point Recommendations

- **Individual Sample Analysis**: For an independent library, run the corresponding module command directly (e.g., `rna run`, `atac run`, `vdj run`).
- **Batch Script Generation**: `rna multi` and `atac multi` generate independent shell scripts for each sample based on a tab-separated list; verify scripts before launching.
- **Multi-Omics and Multiplexing**: Use `multi run` exclusively. Configure via a CSV file: declare `[rna]`, `[atac]`, `[vdj-*]` sections for multi-modal assays, and add `[samples]` for C6 probe demultiplexing.

## Key Configuration Principles

- **Default Values**: Omitted options adopt recommended pipeline defaults. Note that not all options accept the explicit literal string `auto`.
- **Parameter Types**: CLI boolean switches are flags that take no values (e.g., `--no_bam`, `--end5`), whereas in Multi CSV files, boolean values must be explicitly written as `true` or `false`.
- **Precedence & Overrides**: In multi-sample and multi-omics runs, when sample-level overrides conflict with global settings, the inheritance rules defined in each module's parameter documentation apply.

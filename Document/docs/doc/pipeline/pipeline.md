# 分析流程

从输入准备、参考库构建到结果交付，按实验类型选择流程。

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.html">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA 流程</span>
<span class="qs-card-desc">cDNA/oligo 质控 → 比对与计数 → 细胞识别 → 聚类与报告</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="scATAC.html">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC 流程</span>
<span class="qs-card-desc">片段处理 → 微珠合并 → 峰检测与矩阵 → 细胞质控与聚类</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.html">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">V(D)J 流程</span>
<span class="qs-card-desc">质控 → 从头组装 → 注释与过滤 → 克隆型与报告</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.html">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">多组学 (Multi) 流程</span>
<span class="qs-card-desc">CSV 配置 → 模态调度 → 结果归档 → 组合报告</span>
<span class="qs-card-cmd">dnbc4tools multi run</span>
</a>
<a class="qs-card mod-c6" href="c6.html">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 多样本流程</span>
<span class="qs-card-desc">共享文库 → Sample Barcode 解复用 → 逐样本独立交付（可选联合 CRISPR）</span>
<span class="qs-card-cmd">multi run + [samples]</span>
</a>
</div>

## 流程选择建议

- **独立单组学**：独立测序的文库直接进入对应单组学流程（`scRNA`、`scATAC` 或 `scVDJ`）。VDJ 可选使用 RNA `singlecell.csv` 进行微珠映射和细胞过滤；省略 `--beadstrans` 时自动启用 `keep_all_cells`。
- **普通多组学 (Multi)**：同一批样本同时测了 RNA、ATAC 或 VDJ，使用单个 CSV 配置文件统一调度各模块并生成组合报告。
- **C6 多样本 RNA（及 CRISPR）**：使用 Sample Barcode 混合建库的测序数据，通过含 `[samples]` 的配置文件（默认 `read_order,R2R1`）自动完成拆分、逐样本独立定量与报告交付；若搭配 C6 CRISPR 扰动捕获文库，追加 `[crispr]` 分段即可联动完成 Protospacer calling 与 sSeq 敲低分析。

# 参数总览

按分析类型查找命令、参数规范与默认值配置说明。各模块详细参数页面提供完整的参数速查表、参数明细与命令行帮助。

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.html">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA 参数</span>
<span class="qs-card-desc">单细胞转录组（3' / 5'）分析、参考库构建与批量脚本生成</span>
<span class="qs-card-cmd">rna run / mkref / multi</span>
</a>
<a class="qs-card mod-atac" href="scATAC.html">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC 参数</span>
<span class="qs-card-desc">染色质可及性分析、Chromap 索引与参考构建、批量处理</span>
<span class="qs-card-cmd">atac run / mkref / multi</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.html">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">VDJ 参数</span>
<span class="qs-card-desc">TCR/BCR 全长免疫组库组装与克隆型分析</span>
<span class="qs-card-cmd">vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.html">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi 参数</span>
<span class="qs-card-desc">同一样本多模态（RNA + ATAC + VDJ）统一调度与整合报告</span>
<span class="qs-card-cmd">multi run (sectioned CSV)</span>
</a>
<a class="qs-card mod-c6" href="c6.html">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 参数</span>
<span class="qs-card-desc">Sample Barcode 混样拆分、逐样本分析及可选 [crispr] 扰动捕获</span>
<span class="qs-card-cmd">multi run ([samples])</span>
</a>
<a class="qs-card mod-tools" href="tools.html">
<span class="qs-card-top"><span class="doc-module-tag">Tools</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">工具参数</span>
<span class="qs-card-desc">GTF 处理、BAM 转 FASTQ、长染色体切分、FASTQ 裁剪校验与配对检查</span>
<span class="qs-card-cmd">mkgtf / bam2fastq / fqsubC4</span>
</a>
</div>

## 入口选择建议

- **独立单样本分析**：独立文库直接使用对应模块的 `run` 命令（如 `rna run`、`atac run`、`vdj run`）。
- **批量脚本生成**：`rna multi` 与 `atac multi` 用于根据制表符分隔列表一次性生成各样本的独立执行脚本；生成确认无误后再调度执行。
- **多组学及多样本混合**：统一使用 `multi run` 命令。根据需求编写 CSV 配置文件：多模态实验声明 `[rna]`、`[atac]`、`[vdj-*]` 等区块；C6 实验追加 `[samples]` 区块进行条形码分配。

## 参数配置核心原则

- **默认值机制**：省略的可选参数均采用推荐默认值，但注意并非所有参数都接受显式传入字符串 `auto`。
- **参数类型规范**：CLI 命令行中的布尔开关（flag）无需传值（如 `--no_bam`、`--end5`）；而在 Multi CSV 配置文件中，布尔值需明确写作 `true` 或 `false`。
- **优先级与覆盖**：在多样本或多组学流程中，样本级特定配置与全局设置冲突时，以具体参数页面的分段继承与覆盖规则为准。

# Transcriptomic Analysis of Human Stromal Cells under Therapy-Induced Senescence and PQQ-Mediated Senotherapeutic Intervention

Bulk RNA-seq pipeline analyzing therapy-induced senescence in human dermal fibroblasts, and whether PQQ (pyrroloquinoline quinone) modulates the senescence transcriptional program.

## Dataset

- **GEO Accession:** GSE290476
- **BioProject:** PRJNA1228135
- **Organism:** *Homo sapiens*
- **Cell type:** Human dermal fibroblasts
- **Design:** 3 conditions × 3 biological replicates = 9 samples
  - Control (None)
  - Bleomycin (induces therapy-related senescence)
  - Bleomycin + PQQ (senotherapeutic intervention)
- **Sequencing:** Paired-end, 151 bp reads, 18 FASTQ files total (~14–18 Gb/sample)

## Pipeline

**Phase 1 — Dataset Selection**
Dataset evaluated and selected for organism, assay type, clear control/treatment design, and biological replication.

**Phase 2 — Quality Assessment (FastQC v0.12.1)**
- >99.9% of bases at Phred ≥ Q30
- GC content 47–48%, unimodal distribution
- Adapter contamination: 4–5% at 3′ ends
- Overrepresented sequences <1% of reads (mostly poly-G artifacts)
- No critical QC failures across all 18 files

**Phase 3 — Trimming (Trimmomatic v0.40)**
- `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10`, `SLIDINGWINDOW:4:20`, `MINLEN:36`
- Read loss <10% (e.g., one sample: 28.2M → 26.8M reads)
- Adapter content substantially reduced post-trim; GC content and duplication profile unchanged

**Phase 4 — Alignment (HISAT2 v2.2.1)**
- Reference: GRCh38, Ensembl annotation `Homo_sapiens.GRCh38.115.gtf`
- Across 9 samples: 91–92% mapped reads, 88–89% properly paired, <2% singletons, no duplicates detected
- All BAMs sorted and indexed

**Phase 5 — Transcript Assembly & Quantification (StringTie v3.0.3)**
- Reference-guided assembly per sample
- Gene-level abundance tables consolidated via `prepDE.py3` into a raw count matrix

**Phase 6 — Differential Expression (DESeq2 v1.51.6)**
- Input: 85,321 genes × 9 samples (raw counts)
- Negative binomial GLM; log2FC shrinkage via `apeglm`
- PCA: PC1 and PC2 together capture ~50% of variance; clear separation between conditions, tight within-group clustering

| Comparison | Upregulated | Downregulated | Total significant |
|---|---|---|---|
| Bleomycin vs None | 4,581 | 3,373 | **7,954** |
| Bleomycin+PQQ vs Bleomycin | 1,192 | 1,387 | **2,579** |

**Phase 7 — Visualization**
PCA plot, MA plot, volcano plot, and heatmap of top differentially expressed genes.

## Interpretation

- **Bleomycin vs None:** Large-scale transcriptional response (~8k genes), consistent with strong PCA separation. Upregulated genes associated with cell cycle inhibition, DNA damage response, and SASP factors; downregulated genes associated with DNA replication and mitotic machinery.
- **Bleomycin+PQQ vs Bleomycin:** More moderate response (~2.6k genes), roughly balanced up/down, indicating partial modulation of the senescence program by PQQ.

## Tools & Versions

| Tool | Version | Purpose |
|---|---|---|
| FastQC | v0.12.1 | Sequencing quality assessment |
| Trimmomatic | v0.40 | Adapter and quality trimming |
| HISAT2 | v2.2.1 | Genome alignment |
| StringTie | v3.0.3 | Transcript assembly & quantification |
| DESeq2 | v1.51.6 | Differential expression analysis |

## Limitations

- 3 biological replicates per condition — sufficient for DESeq2 modeling but limits statistical power for subtle changes
- Bulk RNA-seq cannot resolve cell-population heterogeneity
- No functional enrichment (GO/KEGG) performed within this pipeline
- Reference-guided assembly limited by GRCh38.115 annotation completeness

## Future Work

- GO/KEGG pathway enrichment on the DEG lists above
- Additional biological replicates to improve statistical power
- qPCR validation of key DEGs
- Single-cell RNA-seq to resolve subpopulation-specific responses
- Multi-omics integration (proteomics/epigenomics)

## Author
**Ritika Bist**
**M.Sc Bioinformatics**
  (sikkibist)

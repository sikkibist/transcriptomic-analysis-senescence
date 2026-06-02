# Transcriptomic Analysis of Human Stromal Cells under Therapy-Induced Senescence and PQQ-Mediated Senotherapeutic Intervention

**Author:** Ritika Bist  
**Program:** M.Sc. Bioinformatics, Banasthali Vidyapith  
**Type:** Independent Research Project (Omics Bioinformatics)

---

## Overview

This project implements a complete bulk RNA-seq analysis pipeline to investigate transcriptomic alterations in human stromal cells under:
- **Therapy-induced senescence** (Bleomycin treatment)
- **PQQ-mediated senotherapeutic intervention** (Bleomycin + PQQ vs Bleomycin alone)

The pipeline was built independently using publicly available data from NCBI GEO, covering all stages from raw data acquisition to differential expression analysis and visualization.

---

## Dataset

| Parameter | Details |
|---|---|
| GEO Accession | GSE290476 |
| BioProject | PRJNA1228135 |
| Organism | *Homo sapiens* |
| Cell Type | Human dermal fibroblasts / stromal cells |
| Experiment Type | Bulk RNA-seq (paired-end, 151 bp) |
| Conditions | Bleomycin-treated (TFEB-KD) vs Wild-type control |
| Biological Replicates | 3 per condition |
| Total Samples | 9 |
| Sequencing Depth | ~14–18 Gb per sample |

---

## Pipeline Overview

```
Raw FASTQ → FastQC/MultiQC → Trimmomatic → HISAT2 → StringTie → DESeq2 → Visualization
```

### Phase 1 — Dataset Selection & Raw Data Acquisition
- Dataset evaluated for organism, experiment type, replicate availability, and relevance to stress-induced senescence
- SRA runs downloaded using `fasterq-dump`
- Sample-to-condition mapping validated before download

### Phase 2 — Quality Assessment (FastQC + MultiQC)
- 18 FASTQ files assessed (paired-end: 9 samples × 2)
- Key metrics: Phred scores ≥ Q30 across all samples, GC content ~47–48% (unimodal, bell-shaped), adapter contamination ~4–5% at 3′ ends
- No critical failures; minor adapter presence flagged for trimming

### Phase 3 — Read Trimming (Trimmomatic)
- Adapter removal: `TruSeq3-PE.fa`
- Parameters: `ILLUMINACLIP:2:30:10`, `SLIDINGWINDOW:4:20`, `MINLEN:36`
- Read loss: <10% across all samples
- Post-trimming adapter content: substantially reduced; GC content stable at ~47%

### Phase 4 — Genome Alignment (HISAT2)
- Reference genome: **GRCh38** (`Homo_sapiens.GRCh38.115.gtf`)
- Splice-aware alignment for accurate exon–exon junction handling
- All 9 samples produced sorted, indexed BAM files

**Alignment Statistics:**

| Sample | Total Reads | Mapped (%) | Properly Paired (%) | Singletons (%) |
|---|---|---|---|---|
| SRR28735502 | 10,146,571 | 91.74 | 88.57 | 1.92 |
| SRR28735503 | 11,172,051 | 91.93 | 88.81 | 1.90 |
| SRR28735504 | 11,249,268 | 91.54 | 88.37 | 1.93 |
| SRR28735505 | 10,581,730 | 91.15 | 87.52 | 2.35 |
| SRR28735506 | 10,713,840 | 92.17 | 89.05 | 1.91 |
| SRR28735507 | 10,610,912 | 91.60 | 88.50 | 1.92 |
| SRR28735508 | 10,584,718 | 91.69 | 88.56 | 1.96 |
| SRR28735509 | 10,396,997 | 91.72 | 88.72 | 1.71 |
| SRR28735510 | 11,049,478 | 92.26 | 89.44 | 1.58 |

### Phase 5 — Transcript Assembly & Quantification (StringTie)
- Reference-guided transcript assembly using GRCh38 annotation
- Gene-level abundance tables generated per sample
- Raw count matrix consolidated using `prepDE.py3`
- Total gene matrix: **85,321 genes × 9 samples**
- Raw counts used as input to DESeq2 (preserves count structure for negative binomial modeling)

### Phase 6 — Differential Expression Analysis (DESeq2)
- Negative binomial GLM fitted to raw counts
- Internal normalization via median-of-ratios method
- Log2 fold-change shrinkage applied (apeglm) for stable visualization
- Two contrasts analyzed:

**DESeq2 Results Summary:**

| Comparison | Upregulated | Downregulated | Total Significant DEGs |
|---|---|---|---|
| Bleomycin vs None | 4,581 | 3,373 | **7,954** |
| Bleomycin/PQQ vs Bleomycin | 1,192 | 1,387 | **2,579** |

**PCA Results:**
- PC1 = 38%, PC2 = 12% (~50% variance captured)
- Clear separation between senescent (treated) and control samples along PC1
- Tight within-group clustering confirms replicate consistency and minimal batch effect

### Phase 7 — Visualization (R)
- **MA Plot** — global DEG distribution; outliers indicate SASP factors, DNA damage response genes, mitotic regulators
- **Heatmap** — top 50 DEGs; samples cluster by condition confirming condition-specific transcriptional program
- **PCA Plot** — global transcriptomic separation between treated and control
- **Volcano Plot** — effect size vs statistical significance; upregulated SASP factors, oxidative stress regulators, cell cycle inhibitors; downregulated DNA replication and mitotic checkpoint genes

---

## Biological Interpretation

**Bleomycin-induced senescence** triggered a strong transcriptional response (~8k DEGs), consistent with therapy-induced premature senescence (TIPS). Upregulated genes reflect core senescence hallmarks: SASP factors, DNA damage response, cell cycle arrest (p21/p53 pathway). Downregulated genes include DNA replication machinery and mitotic regulators.

**PQQ intervention** partially modulated bleomycin-induced changes (~2.5k DEGs), with roughly balanced up/downregulation suggesting both rescued and further induced genes — consistent with partial senotherapeutic activity.

---

## Tools & Versions

| Tool | Version | Purpose |
|---|---|---|
| FastQC | v0.12.1 | Sequencing quality assessment |
| MultiQC | — | Aggregate QC reporting |
| Trimmomatic | v0.40 | Adapter and quality trimming |
| HISAT2 | v2.2.1 | Splice-aware genome alignment |
| StringTie | v3.0.3 | Transcript assembly & quantification |
| DESeq2 | v1.51.6 | Differential expression analysis |
| R | — | Statistical analysis & visualization |

---

## Repository Structure

```
├── figures/          # MA plot, heatmap, PCA plot, volcano plot
├── report/           # Full project report (PDF)
└── README.md
```

---

## Limitations & Future Directions

**Current limitations:**
- 3 biological replicates per condition (limits statistical power for subtle changes)
- Bulk RNA-seq cannot resolve cellular heterogeneity
- Functional enrichment (GO/KEGG) not yet performed

**Planned extensions:**
- Gene Ontology and KEGG pathway enrichment analysis
- Single-cell RNA-seq to resolve subpopulation-specific responses
- Multi-omics integration (proteomics/epigenomics)
- Experimental validation of key DEGs via qPCR

---

## Contact

**Ritika Bist**  
M.Sc. Bioinformatics, Banasthali Vidyapith  
GitHub: [sikkibist](https://github.com/sikkibist)

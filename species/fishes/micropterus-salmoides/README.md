<!-- congen:begin body -->
# *Micropterus salmoides* · Largemouth bass

**Reference assembly**  [GCA_019677235.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_019677235.1/) · **HNU_Msal_1.0** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**150 samples** · **9.4×** median depth (8.5–34.1×) · **13,284,715** sites · **124** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

115 fitted, 5 projected, 30 not in the PCA. 30,879 SNPs on the autosomal panel. Percentages show variance in the fit. [PCA scores](sample_qc/pca/pca.tsv) · [Sample roles](sample_qc/pca/pca_cohort.tsv)

Report PCA of the QC-passing fish (all bred lines): PC1 separates the Taiwan-route farmed lineage (TWL, TL and the Fujian fish) from the Guangdong-Zhejiang selected lines, and PC2 sets apart the recently imported US stocks (WL, AL, PL); hollow points are projected first-degree relatives.

No sample has coordinates for a map. 5 samples have a recorded place name. The [sample table](sample_qc.tsv) includes location notes for 150 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | 64 | 46 |
| Recent US-introduced stocks (WL, AL, PL) | 16 | 16 |
| Taiwan-route lineage (TWL, TL, LM, LM-D) | 69 | 62 |
| Unassigned | 1 | 0 |
| **Total** | **150** | **124** |

[Population assignments and evidence](populations.tsv) · [Sampling and provenance notes](sample_qc.tsv)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| bred line | 129 | 104 |
| bred line (possible) | 21 | 20 |

DNA quality among samples passing QC · **110** pass · **10** pass with notes · **4** pass with concern

**26 samples failed QC.** These include 24 duplicate records. [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 150 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 124 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/vcfs/raw.vcf.gz.tbi) | 7.9 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/callable_sites/callable_sites.bed) | 5.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/qc/plink_input.vcf.gz.csi) | 66.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 124
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **530.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1
sample=SAMN20310102
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_019677235.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **64 samples** · [PRJNA856472](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA856472)
  - Sun CF, Zhang XH, Dong JJ, You XX, Tian YY, Gao FY, Zhang HT, Shi Q, Ye X (2023) Whole-genome resequencing reveals recent signatures of selection in five populations of largemouth bass (Micropterus salmoides). Zoological Research 44(1):78-89 [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274) · [evidence](sample_qc/papers.md#prjna856472)
- **51 samples** · [PRJNA1012887](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1012887)
  - Zhang X, Dong J, Ruan Z, Gao F, Zhou W, You X, Chen J, Shi Q, Ye X, Sun C (2025) Identification and characterization of a male-specific region in largemouth bass (Micropterus salmoides) by whole-genome sequencing, resequencing and genomics comparison. Frontiers in Marine Science 12:1586534 [doi:10.3389/fmars.2025.1586534](https://doi.org/10.3389/fmars.2025.1586534) · [evidence](sample_qc/papers.md#prjna1012887)
- **20 samples** · [PRJNA748185](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA748185)
  - Han W, Qi M, Ye K, He Q, Yekefenhazi D, Xu D, Han F, Li W (2024) Genome-wide association study for growth traits with 1066 individuals in largemouth bass (Micropterus salmoides). Frontiers in Molecular Biosciences 11:1443522 [doi:10.3389/fmolb.2024.1443522](https://doi.org/10.3389/fmolb.2024.1443522) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna748185-1)
  - *no publication found* · 17 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna748185-2)
- **11 samples** · [PRJNA1086802](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1086802)
  - Liu K, Meng Q, Shi W, Xie N (2025) Genetic Diversity and Structure of Largemouth Black Bass in Aquaculture Using Whole-genome SSR and SNP Markers. Turkish Journal of Fisheries and Aquatic Sciences 26(2):TRJFAS27297 [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297) · [evidence](sample_qc/papers.md#prjna1086802)
- **3 samples** · [PRJNA858961](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA858961)
  - Du J, Li S, Shao J, Song H, Jiang P, Lei C, Bai J, Han L (2022) Genetic diversity analysis and development of molecular markers for the identification of largemouth bass (Micropterus salmoides L.) based on whole-genome re-sequencing. Frontiers in Genetics 13:936610 [doi:10.3389/fgene.2022.936610](https://doi.org/10.3389/fgene.2022.936610) · [evidence](sample_qc/papers.md#prjna858961)
- **1 sample** · [PRJNA785747](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA785747)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna785747)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 27706](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=27706) |
| Reference | HNU_Msal_1.0 · `GCA_019677235.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 150 sheet rows · 150 samples · 202 contigs |
| Depth | Median and range across all 150 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

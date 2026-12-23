<!-- congen:begin body -->
# *Rhinolophus affinis* · Intermediate horseshoe bat

**Reference assembly**  [GCA_043728065.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_043728065.1/) · **ASM4372806v1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**24 wild samples** · **13.4×** median depth (10.7–20.1×) · **89,564,132** sites · **22** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **1 of 22** default samples. Larger symbols indicate more samples at a site. **21** have only a place name. The PCA uses **22 fitted samples** and 50,488 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| R. a. hainanus | China | 5 | 5 | 0 |
| R. a. himalayanus | China | 15 | 13 | 1 |
| R. a. macrurus | China | 4 | 4 | 0 |
| **Total** | | **24** | **22** | **1** |

**Place names without coordinates** · China (11) · China: Anhui (5) · China: Hainan (5). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (41%) separates himalayanus from the macrurus and hainanus bats and PC2 (11%) separates hainanus from macrurus, as in P1; PC3 (4%) splits the himalayanus bats of the Anhui area from those of Yunnan. All 22 fitted bats are the default cohort, so this is the structure users must model. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**22 of 24** pass sample QC. **22** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Rhinolophus_affinis-S4](sample_qc/decisions.md#dec2) | R. a. himalayanus | QC failure |
| [Rhinolophus_affinis-S5](sample_qc/decisions.md#dec3) | R. a. himalayanus | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 24 samples**. The [cohort table](unrelated.tsv) identifies the 22 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_043728065.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_043728065.1/vcfs/raw.vcf.gz.tbi) | 14.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_043728065.1/callable_sites/callable_sites.bed) | 7.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_043728065.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_043728065.1/qc/plink_input.vcf.gz.csi) | 17.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 22
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **22 samples** · [PRJNA993631](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA993631)
  - Zhao L, Yuan J, Wang G, Jing H, Huang C, Xu L, Xu X, Sun T, Chen W, Mao X, Li G. 2024. Chromosome-level genome and population genomics of the intermediate horseshoe bat (Rhinolophus affinis) reveal the molecular basis of virus tolerance in Rhinolophus and echolocation call frequency variation. Zoological Research 45(5):1147-1160 [doi:10.24272/j.issn.2095-8137.2024.027](https://doi.org/10.24272/j.issn.2095-8137.2024.027) · 20 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna993631-1)
  - Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear mismatch alters nuclear gene expression in naturally introgressed Rhinolophus bats. Frontiers in Zoology 18:42 [doi:10.1186/s12983-021-00424-x](https://doi.org/10.1186/s12983-021-00424-x) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna993631-2)
- **2 samples** · [PRJNA740148](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA740148)
  - Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear mismatch alters nuclear gene expression in naturally introgressed Rhinolophus bats. Frontiers in Zoology 18:42 [doi:10.1186/s12983-021-00424-x](https://doi.org/10.1186/s12983-021-00424-x) · [evidence](sample_qc/papers.md#prjna740148)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 59477](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=59477) |
| Reference | ASM4372806v1 · `GCA_043728065.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 24 sheet rows · 24 samples · 2194 contigs |
| Depth | Median and range across all 24 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

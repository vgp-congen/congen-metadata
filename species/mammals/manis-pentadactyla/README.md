<!-- congen:begin body -->
# *Manis pentadactyla* · Chinese pangolin

**Reference assembly**  [GCA_030020395.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030020395.1/) · **mManPen7.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**60 samples** · **13.1×** median depth (8.1–76.8×) · **117,435,951** sites · **55** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **23 of 55** default samples. Larger symbols indicate more samples at a site. **19** have only a place name. **13** have no reported location. The PCA uses **55 fitted samples** and 18,790 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| MPA lineage (Hu et al. MPB) | Unknown | 8 | 8 | 0 |
| MPB2 (east and south China) | China, unknown | 3 | 3 | 0 |
| Mainland MPB1 (Yunnan) | China, unknown | 14 | 12 | 0 |
| Taiwan Northern | Taiwan | 12 | 12 | 8 |
| Taiwan non-Northern | Taiwan | 22 | 20 | 15 |
| Unassigned | Unknown | 1 | 0 | 0 |
| **Total** | | **60** | **55** | **23** |

**Place names without coordinates** · China: Hainan (1) · China: Yunnan (8) · China: Zhejiang (1) · Taiwan (6) · Taiwan: Kaohsiung (3). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the divergent MPA lineage (seized animals, likely Myanmar), PC2 Taiwan from the mainland, PC3 Northern from non-Northern Taiwan and PC4 east China (MP95, MP-LG, MP96) from Yunnan. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**55 of 60** pass sample QC. **55** enter the default cohort. 52 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [MP10](sample_qc/decisions.md#dec10) | Mainland MPB1 (Yunnan) | QC failure |
| [zh01](sample_qc/decisions.md#dec9) | Mainland MPB1 (Yunnan) | QC failure |
| [MPP11](sample_qc/decisions.md#dec11) | Taiwan non-Northern | QC failure |
| [MPP29](sample_qc/decisions.md#dec12) | Taiwan non-Northern | QC failure |
| [MP20](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 60 samples**. The [cohort table](unrelated.tsv) identifies the 55 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/filtered.vcf.gz.tbi) | 47.8 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/raw.vcf.gz.tbi) | 32.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/callable_sites.bed) | 11.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/plink_input.vcf.gz.csi) | 32.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **47.8 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 55

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1
bcftools view -S default.txt -Oz -o manis-pentadactyla.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index manis-pentadactyla.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,625.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1
sample=SAMN01943338
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **35 samples** · [PRJNA1144830](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1144830)
  - Zhai TY, Wang JC, Zhan GQ, Hu JY, Yu L (2025) Population genomic landscapes and insights for conservation of the critically endangered island-endemic Chinese pangolin in Taiwan. Science China Life Sciences [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6) · [evidence](sample_qc/papers.md#prjna1144830)
- **21 samples** · [PRJNA529540](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529540)
  - Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814 [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) · [evidence](sample_qc/papers.md#prjna529540)
- **1 sample** · [PRJNA1114675](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1114675)
  - Lan T, Tian Y, Shi M, Liu B, et al. (2025) Enhancing inbreeding estimation and global conservation insights through chromosome-level assemblies of the Chinese and Malayan pangolin. GigaScience 14:giaf003 [doi:10.1093/gigascience/giaf003](https://doi.org/10.1093/gigascience/giaf003) · [evidence](sample_qc/papers.md#prjna1114675)
- **1 sample** · [PRJNA20331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA20331)
  - Choo SW, Rayko M, Tan TK, Hari R, et al. (2016) Pangolin genomes and the evolution of mammalian scales and immunity. Genome Research 26(10):1312-1322 [doi:10.1101/gr.203521.115](https://doi.org/10.1101/gr.203521.115) · [evidence](sample_qc/papers.md#prjna20331)
- **1 sample** · [PRJNA298142](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA298142)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna298142)
- **1 sample** · [PRJNA529512](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529512)
  - Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814 [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) · [evidence](sample_qc/papers.md#prjna529512)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 143292](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=143292) |
| Reference | mManPen7.hap1 · `GCA_030020395.1` · paired RefSeq `GCF_030020395.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 89 sheet rows · 60 samples · 662 contigs |
| Depth | Median and range across all 60 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

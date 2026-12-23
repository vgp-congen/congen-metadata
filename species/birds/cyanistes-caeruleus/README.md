<!-- congen:begin body -->
# *Cyanistes caeruleus* · Blue tit

**Reference assembly**  [GCA_971803275.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_971803275.1/) · **bCyaCae1.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**76 wild samples** · **20.5×** median depth (13.8–50.2×) · **61,775,415** sites · **61** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **61 of 61** default samples. Larger symbols indicate more samples at a site. The PCA uses **61 fitted samples** and 21,010 SNPs. The detailed report includes 15 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Westerholz (southern Germany) | Germany | 76 | 61 | 61 |
| **Total** | | **76** | **61** | **61** |

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

No population structure: each axis explains under 3 % and its extremes are families of second-degree relatives; the 2012 conventional-library bird BT333_1 sits inside the linked-read cloud, and the three sampling categories overlap. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**76 of 76** pass sample QC. **61** enter the default cohort. 59 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (15)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [P11159_104_custom](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11159_106_custom](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_302](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_307](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_310](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_314](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_317](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_319](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_330](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_331](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_335](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_419](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P11557_429](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P14757_1006](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |
| [P14757_1008](sample_qc/README.md#choosing-samples) | Westerholz (southern Germany) | relatedness |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 76 samples**. The [cohort table](unrelated.tsv) identifies the 61 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/vcfs/filtered.vcf.gz.tbi) | 38.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/vcfs/raw.vcf.gz.tbi) | 26.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/callable_sites/callable_sites.bed) | 2.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/qc/plink_input.vcf.gz.csi) | 50.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **38.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 61

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1
bcftools view -S default.txt -Oz -o cyanistes-caeruleus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index cyanistes-caeruleus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,265.2 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1
sample=SAMN03734925
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_971803275.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **75 samples** · [PRJNA759394](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA759394)
  - Mueller JC, Botero-Delgadillo E, Espíndola-Hernández P, Gilsenan C, Ewels P, Gruselius J, Kempenaers B (2022) Local selection signals in the genome of blue tits emphasize regulatory and neuronal evolution. Molecular Ecology 31(5):1504-1514 [doi:10.1111/mec.16345](https://doi.org/10.1111/mec.16345) · [evidence](sample_qc/papers.md#prjna759394)
- **1 sample** · [PRJNA284903](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA284903)
  - Mueller JC, Kuhl H, Timmermann B, Kempenaers B (2016) Characterization of the genome and transcriptome of the blue tit Cyanistes caeruleus: polymorphisms, sex-biased expression and selection signals. Molecular Ecology Resources 16(2):549-561 [doi:10.1111/1755-0998.12450](https://doi.org/10.1111/1755-0998.12450) · [evidence](sample_qc/papers.md#prjna284903)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 156563](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=156563) |
| Reference | bCyaCae1.hap1.1 · `GCA_971803275.1` · paired RefSeq `GCF_971803275.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 76 sheet rows · 76 samples · 456 contigs |
| Depth | Median and range across all 76 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

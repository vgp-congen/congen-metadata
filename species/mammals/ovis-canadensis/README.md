<!-- congen:begin body -->
# *Ovis canadensis* · Bighorn sheep

**Reference assembly**  [GCA_042477335.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_042477335.2/) · **ARS-UI_OviCan_v2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**17 samples** · **17.1×** median depth (6.9–25.6×) · **15,114,857** sites · **6** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 6 samples are in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **6 of 6** default samples. Larger symbols indicate more samples at a site. The PCA uses **11 fitted samples** and 48,465 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the two desert bighorns from the Rocky Mountain animals; PC2 separates the ISGC animals and bighorn11 from the other five Chen et al. bighorns, so the default cohort samples more than one herd but mostly one.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Desert bighorn | Unknown | 2 | 0 | 0 |
| Rocky Mountain bighorn | USA, unknown | 15 | 6 | 6 |
| **Total** | | **17** | **6** | **6** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**11 of 17** pass sample QC. **6** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (11)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [OviCan_1_DISCOVAR](sample_qc/decisions.md#dec7) | Desert bighorn | sample type |
| [Sample2891](sample_qc/decisions.md#dec8) | Desert bighorn | sample type |
| [NT](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |
| [OCAN_OCAN1](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | sample type |
| [OCAN_OCAN2](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | sample type |
| [OCAN_OCAN3](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | sample type |
| [SRCR](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |
| [SRGD](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |
| [ST](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |
| [WBN](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |
| [WBO](sample_qc/README.md#choosing-samples) | Rocky Mountain bighorn | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 17 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **6 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/vcfs/raw.vcf.gz.tbi) | 2.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/callable_sites/callable_sites.bed) | 9.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/qc/plink_input.vcf.gz.csi) | 14.8 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 6
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **533.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2
sample=SAMN21500164
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_042477335.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **6 samples** · [PRJNA277231](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA277231)
  - Kardos M, Luikart G, Bunch R, Dewey S, Edwards W, McWilliam S, Stephenson J, Allendorf FW, Hogg JT, Kijas J (2015) Whole-genome resequencing uncovers molecular signatures of natural and sexual selection in wild bighorn sheep. Molecular Ecology 24:5616-5632 [doi:10.1111/mec.13415](https://doi.org/10.1111/mec.13415) · [evidence](sample_qc/papers.md#prjna277231)
- **6 samples** · [PRJNA764308](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA764308)
  - Chen ZH, Xu YX, Xie XL, Wang DF, Aguilar-Gómez D, Liu GJ, et al., Coltman DW, Lenstra JA, Nielsen R, Li MH (2021) Whole-genome sequence analysis unveils different origins of European and Asiatic mouflon and domestication-related genes in sheep. Communications Biology 4:1307 [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4) · [evidence](sample_qc/papers.md#prjna764308)
- **3 samples** · [PRJNA160933](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA160933)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna160933)
- **1 sample** · [PRJNA399410](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399410)
  - Zoonomia Consortium (Genereux DP, Serres A, Armstrong J, et al.) (2020) A comparative genomics multitool for scientific discovery and conservation. Nature 587:240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399410)
- **1 sample** · [PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 37174](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=37174) |
| Reference | ARS-UI_OviCan_v2 · `GCA_042477335.2` · paired RefSeq `GCF_042477335.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 24 sheet rows · 17 samples · 41 contigs |
| Depth | Median and range across all 17 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

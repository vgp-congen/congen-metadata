<!-- congen:begin body -->
# *Phoxinus phoxinus* · Eurasian minnow

**Reference assembly**  [GCA_949152265.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949152265.1/) · **fPhoPho1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**54 wild samples** · **13.8×** median depth (8.5–25.7×) · **78,582,517** sites · **26** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **26 of 26** default samples. Larger symbols indicate more samples at a site. The PCA uses **26 fitted samples** and 33,325 SNPs. The detailed report includes 16 additional projections.

Axes fitted on the 26 PRJNA1288365 P. phoxinus: PC1 separates the Meuse fish from the Sieg-system fish; the 16 genetically divergent PRJNA1166076 fish are projected (hollow) and carry little information on these within-P. phoxinus axes.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Meuse (upper Meuse, France) | France | 6 | 6 | 6 |
| Rhenish Massif streams lineage (PRJNA1166076) | Germany | 28 | 0 | 0 |
| Sieg system (Rhine) | Germany | 20 | 20 | 20 |
| **Total** | | **54** | **26** | **26** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**42 of 54** pass sample QC. **26** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (28)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AN02_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN02_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN05_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN07_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN09_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN09_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN10_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN10_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN11_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN11_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN14_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN17_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN17_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN18_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN18_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN23_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN23_gill](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN23_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN24_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN24_gill](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN25_gill](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN25_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN29_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN30_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN32_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |
| [AN32_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN33_fin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | QC failure |
| [AN33_skin](sample_qc/README.md#choosing-samples) | Rhenish Massif streams lineage (PRJNA1166076) | ancestry |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 54 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **26 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/vcfs/raw.vcf.gz.tbi) | 25.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/callable_sites/callable_sites.bed) | 7.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/qc/plink_input.vcf.gz.csi) | 33.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 26
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **363.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1
sample=SAMN49844448
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949152265.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **28 samples** · [PRJNA1166076](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1166076)
  - Macphee A, Oriowo TO, Sternberg N, Stange M (2025). Comparison of whole genome sequencing performance from fish swabs and fin clips. BMC Research Notes 18:15 (PMC11734550) [doi:10.1186/s13104-024-07075-1](https://doi.org/10.1186/s13104-024-07075-1) · [evidence](sample_qc/papers.md#prjna1166076)
- **26 samples** · [PRJNA1288365](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1288365)
  - Oriowo TO, Smith SH, Thorman J, Sternberg N, Böhne A, Stange M (2026). Different sex determination systems in two closely related Eurasian minnow (Phoxinus) species. Heredity 135(4):259-270 (PMC13102953) [doi:10.1038/s41437-026-00827-8](https://doi.org/10.1038/s41437-026-00827-8) · [evidence](sample_qc/papers.md#prjna1288365)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 58324](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=58324) |
| Reference | fPhoPho1.1 · `GCA_949152265.1` · paired RefSeq `GCF_949152265.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 54 sheet rows · 54 samples · 125 contigs |
| Depth | Median and range across all 54 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

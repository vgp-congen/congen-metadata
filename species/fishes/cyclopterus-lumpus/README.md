<!-- congen:begin body -->
# *Cyclopterus lumpus* · Lumpfish

**Reference assembly**  [GCA_009769545.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009769545.1/) · **fCycLum1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**66 samples** · **13.6×** median depth (11.2–57.2×) · **11,157,720** sites · **64** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **64 of 64** default samples. Larger symbols indicate more samples at a site. The PCA uses **65 fitted samples** and 21,062 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC2 partly separates spring from autumn spawners at both grounds, as the source paper found; PC1 is pulled by the single fitted Canadian fish (the genome sample, Northwest Atlantic).

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Northwest Atlantic | Canada (Atlantic Ocean), unknown | 2 | 0 | 0 |
| Norwegian coast | Norway | 64 | 64 | 64 |
| **Total** | | **66** | **64** | **64** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**66 of 66** pass sample QC. **64** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Atl_lmp](sample_qc/README.md#choosing-samples) | Northwest Atlantic | DNA quality |

**Excluded by design** · [SAMN12629502](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 66 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **64 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009769545.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009769545.1/vcfs/raw.vcf.gz.tbi) | 4.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009769545.1/callable_sites/callable_sites.bed) | 2.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009769545.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009769545.1/qc/plink_input.vcf.gz.csi) | 39.2 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 64
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **64 samples** · [PRJNA1218516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1218516)
  - Horaud M, Raventós N, Præbel K, Galià-Camps C, Pegueroles C, Carreras C, Pascual M, Tuset VM, Bhat S, Lynghammar A (2025). Allochrony in Atlantic Lumpfish: Genomic and Otolith Shape Divergence Between Spring and Autumn Spawners. Ecology and Evolution 15(2):e70946 [doi:10.1002/ece3.70946](https://doi.org/10.1002/ece3.70946) · [evidence](sample_qc/papers.md#prjna1218516)
- **1 sample** · [PRJNA1462766](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1462766)
  - Holborn MK, Einfeldt AL, Kess T, Duffy SJ, Messmer AM, Langille BL, Brachmann MK, Gauthier J, Bentzen P, Knutsen TM, Kent M, Boyce D, Bradbury IR (2022). Reference genome of lumpfish Cyclopterus lumpus Linnaeus provides evidence of male heterogametic sex determination through the AMH pathway. Molecular Ecology Resources 22(4):1427-1439 [doi:10.1111/1755-0998.13565](https://doi.org/10.1111/1755-0998.13565) · [evidence](sample_qc/papers.md#prjna1462766)
- **1 sample** · [PRJNA781657](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA781657)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna781657)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8103](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8103) |
| Reference | fCycLum1.pri · `GCA_009769545.1` · paired RefSeq `GCF_009769545.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 68 sheet rows · 66 samples · 49 contigs |
| Depth | Median and range across all 66 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

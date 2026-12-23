<!-- congen:begin body -->
# *Tautogolabrus adspersus* · Cunner

**Reference assembly**  [GCA_020745685.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_020745685.1/) · **fTauAds1.pri.cur** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**150 wild samples** · **11.3×** median depth (1.0–24.7×) · **23,646,774** sites · **126** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **126 of 126** default samples. Larger symbols indicate more samples at a site. The PCA uses **126 fitted samples** and 37,868 SNPs.

PC1 (1.3%) orders the Atlantic Canada fish from Nova Scotia and New Brunswick through western and northeastern to southeastern Newfoundland, the regional pattern the study reported; PC2 is driven by one fish (GBA2019_9). Tuckerton larvae and failed fish are not shown.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Atlantic Canada | Canada | 133 | 126 | 126 |
| New Jersey (Tuckerton) | USA | 17 | 0 | 0 |
| **Total** | | **150** | **126** | **126** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**128 of 150** pass sample QC. **126** enter the default cohort. 124 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (24)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [ALD2019-28](sample_qc/README.md#choosing-samples) | Atlantic Canada | QC failure |
| [ARN2019_14](sample_qc/README.md#choosing-samples) | Atlantic Canada | QC failure |
| [ARN2019_18](sample_qc/README.md#choosing-samples) | Atlantic Canada | QC failure |
| [BTN2019_43](sample_qc/README.md#choosing-samples) | Atlantic Canada | QC failure |
| [RKHM2019_14](sample_qc/README.md#choosing-samples) | Atlantic Canada | QC failure |
| [RKHM2019_21](sample_qc/README.md#choosing-samples) | Atlantic Canada | DNA quality |
| [WHI2019_24](sample_qc/README.md#choosing-samples) | Atlantic Canada | DNA quality |
| [NS.1725.004.UDP0101_i7---UDP0101_i5.TUK2012-1-512-2](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0106_i7---UDP0106_i5.TUK2012-2-412-6](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0107_i7---UDP0107_i5.TUK2012-2-58-82](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0110_i7---UDP0110_i5.TUK2012-2-812-2](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0112_i7---UDP0112_i5.TUK2012-2-1011-2](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0113_i7---UDP0113_i5.TUK2012-2-1128-1](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0119_i7---UDP0119_i5.TUK2012-2-1710-3](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0120_i7---UDP0120_i5.TUK2012-2-1811-9](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0123_i7---UDP0123_i5.TUK2012-2-218-34](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0127_i7---UDP0127_i5.TUK2012-2-2511-6](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0137_i7---UDP0137_i5.TUK2012-2-3518-6](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0138_i7---UDP0138_i5.TUK2012-2-3611-6](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0141_i7---UDP0141_i5.TUK2012-2-395-89](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0142_i7---UDP0142_i5.TUK2012-2-4017-0](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0144_i7---UDP0144_i5.TUK2012-2-4212-1](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0146_i7---UDP0146_i5.TTUK2012-3-216-1](sample_qc/decisions.md#dec4) | New Jersey (Tuckerton) | QC failure |
| [NS.1725.004.UDP0148_i7---UDP0148_i5.TUK2012-3-414-3](sample_qc/README.md#choosing-samples) | New Jersey (Tuckerton) | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 150 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **126 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745685.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745685.1/vcfs/raw.vcf.gz.tbi) | 15.9 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745685.1/callable_sites/callable_sites.bed) | 2.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745685.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745685.1/qc/plink_input.vcf.gz.csi) | 76.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 126
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **150 samples** · [PRJNA982083](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA982083)
  - Nugent CM, Kess T, Brachmann MK, Langille BL, Duffy SJ, Lehnert SJ, Wringe BF, Bentzen P, Bradbury IR (2023) Whole-genome sequencing reveals fine-scale environment-associated divergence near the range limits of a temperate reef fish. Molecular Ecology 32(17):4742-4762 [doi:10.1111/mec.17063](https://doi.org/10.1111/mec.17063) · [evidence](sample_qc/papers.md#prjna982083)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 34787](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=34787) |
| Reference | fTauAds1.pri.cur · `GCA_020745685.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 150 sheet rows · 150 samples · 64 contigs |
| Depth | Median and range across all 150 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

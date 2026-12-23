<!-- congen:begin body -->
# *Pleuronectes platessa* · European plaice

**Reference assembly**  [GCA_947347685.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_947347685.1/) · **fPlePla1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**22 wild samples** · **9.1×** median depth (6.6–44.8×) · **29,972,689** sites · **22** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **13 of 22** default samples. Larger symbols indicate more samples at a site. **9** have only a place name. The PCA uses **22 fitted samples** and 36,971 SNPs.

PC1 separates the 9 Iceland fish from the 13 shelf fish. Within the shelf, PC2 follows sequencing depth (r = -0.89) and PC3 is driven by the lowest-depth fish (SAMEA6519833), so neither marks geography.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Continental shelf (North Sea to Baltic) | Belt Sea, Bornholm Basin, Gdansk Deep, Kattegat, North Sea | 13 | 13 | 13 |
| Iceland | Iceland | 9 | 9 | 0 |
| **Total** | | **22** | **22** | **13** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (9)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Sample_57-F10-plaice1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519857/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_58-G10-plaice2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519858/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_60-A11-plaice12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519860/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_61-B11-plaice13](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519861/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_62-C11-plaice14](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519862/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_63-F11-plaice5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519863/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_64-G11-plaice6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519864/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_65-H11-plaice7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519865/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |
| [Sample_66-A12-plaice8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519866/) | Iceland | Sampled in Iceland in November 2018; site and coordinates not reported. |

</details>

## Sample quality and selection

**22 of 22** pass sample QC. **22** enter the default cohort. 21 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 22 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **22 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/vcfs/raw.vcf.gz.tbi) | 4.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/callable_sites/callable_sites.bed) | 4.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/qc/plink_input.vcf.gz.csi) | 17.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 22
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **21 samples** · [PRJEB36564](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36564)
  - Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551) [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) · [evidence](sample_qc/papers.md#prjeb36564)
- **1 sample** · [PRJEB36560](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36560)
  - Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551) [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) · [evidence](sample_qc/papers.md#prjeb36560)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8262](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8262) |
| Reference | fPlePla1.1 · `GCA_947347685.1` · paired RefSeq `GCF_947347685.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 53 sheet rows · 22 samples · 356 contigs |
| Depth | Median and range across all 22 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

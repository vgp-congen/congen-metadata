<!-- congen:begin body -->
# *Salvelinus alpinus* · Arctic char

**Reference assembly**  [GCA_054100595.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_054100595.1/) · **fSalAlp3.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**148 samples** · **12.0×** median depth (7.2–29.1×) · **323,575,561** sites · **90** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **79 of 90** default samples. Larger symbols indicate more samples at a site. **11** have only a place name. The PCA uses **126 fitted samples** and 4,925 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 (40%) separates the Canadian Arctic-lineage fish from all European fish, with the admixed southern Canadian sites between the northern sites and Europe; PC2 separates the Swedish lakes from Loch Dughaill, PC3 the Swedish breeding programme, PC4 the Icy Waters strain and the Nunavik (TJL) fish.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Canadian Arctic North | Canada | 28 | 27 | 27 |
| Canadian Arctic South | Canada | 30 | 30 | 30 |
| Icy Waters Tree River strain | Canada | 2 | 0 | 0 |
| Lilla Bävervattnet | Sweden | 10 | 10 | 10 |
| Lilla Stensjön | Sweden | 7 | 7 | 7 |
| Loch Dughaill benthic | United Kingdom | 7 | 7 | 0 |
| Loch Dughaill pelagic | United Kingdom | 4 | 4 | 0 |
| Sigerfjord farm stock | Unknown | 15 | 0 | 0 |
| Swedish breeding programme (Arctic Superior) | Sweden | 39 | 0 | 0 |
| Unassigned | Unknown | 1 | 0 | 0 |
| Ånnsjön | Sweden | 5 | 5 | 5 |
| **Total** | | **148** | **90** | **79** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (11)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [ELT06666](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135495/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06673](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135496/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06676](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135498/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06680](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135500/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06681](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135501/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06683](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135503/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06684](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135504/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06707](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135509/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06745](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135511/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06747](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135513/) | United Kingdom: Scotland, Loch Dughaill | — |
| [ELT06749](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135515/) | United Kingdom: Scotland, Loch Dughaill | — |

</details>

## Sample quality and selection

**126 of 148** pass sample QC. **90** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (58)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [lcWGS data for Salvelinus alpinus (depth = 6X)](sample_qc/decisions.md#dec20) | Canadian Arctic North | QC failure |
| [J10A](sample_qc/README.md#choosing-samples) | Icy Waters Tree River strain | sample type |
| [J10B](sample_qc/README.md#choosing-samples) | Icy Waters Tree River strain | sample type |
| [N-f-22](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-38](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-41](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-42](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-48](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-56](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-67](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-75](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-f-79](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-105](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-118](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-125](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-126](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-22](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [N-m-54](sample_qc/README.md#choosing-samples) | Sigerfjord farm stock | sample type |
| [13-f-174](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [13-f-221](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [13-f-234](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [13-f-240](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [13-f-242](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [13-m-94](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [17-f-2243](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [17-f-4038](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [17-m-1327](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [17-m-2234](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [17-m-2959](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [AC-2017-s-374](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-390](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-391](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-395](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-396](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-397](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-403](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-405](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-416](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [AC-2017-s-417](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [ac-21-l-324](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-l-336](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-l-366](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-n-228](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-n-257](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-n-269](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [ac-21-n-281](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | sample type |
| [s-2020-293](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-309](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-320](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-322](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-326](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-336](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-337](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-339](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-348](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-353](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [s-2020-368](sample_qc/README.md#choosing-samples) | Swedish breeding programme (Arctic Superior) | QC failure |
| [J18A](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 148 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **90 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/vcfs/raw.vcf.gz.tbi) | 143.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/callable_sites/callable_sites.bed) | 20.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/qc/plink_input.vcf.gz.csi) | 61.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 90
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,849.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1
sample=SAMEA113579292
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_054100595.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 7 BioProjects</strong></summary>

- **58 samples** · [PRJNA1031558](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031558)
  - Dallaire X, Normandeau E, Brazier T, Harris L, et al. 2025. Leveraging whole genomes, mitochondrial DNA and haploblocks to decipher complex demographic histories: an example from a broadly admixed Arctic fish. Molecular Ecology 34:e17772 [doi:10.1111/mec.17772](https://doi.org/10.1111/mec.17772) · [evidence](sample_qc/papers.md#prjna1031558)
- **26 samples** · [PRJNA860083](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA860083)
  - Pappas F, Kurta K, Vanhala T, Jeuthe H, et al. 2023. Whole-genome re-sequencing provides key genomic insights in farmed Arctic charr (Salvelinus alpinus) populations of anadromous and landlocked origin from Scandinavia. Evolutionary Applications 16:797–813 [doi:10.1111/eva.13537](https://doi.org/10.1111/eva.13537) · [evidence](sample_qc/papers.md#prjna860083)
- **22 samples** · [PRJEB62707](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB62707)
  - Saha A, Kurland S, Kutschera VE, Díez-del-Molino D, et al. 2024. Monitoring genome-wide diversity over contemporary time with new indicators applied to Arctic charr populations. Conservation Genetics 25:513–531 [doi:10.1007/s10592-023-01586-3](https://doi.org/10.1007/s10592-023-01586-3) · [evidence](sample_qc/papers.md#prjeb62707)
- **21 samples** · [PRJNA803600](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA803600)
  - Pappas F, Johnsson M, Andersson G, Debes PV, et al. 2025. Sperm DNA methylation landscape and its links to male fertility in a non-model teleost using EM-seq. Heredity 134:293–305 [doi:10.1038/s41437-025-00756-y](https://doi.org/10.1038/s41437-025-00756-y) · [evidence](sample_qc/papers.md#prjna803600)
- **11 samples** · [PRJNA808978](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA808978)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna808978)
- **7 samples** · [PRJNA946925](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA946925)
  - Kurta K, Jeuthe H, Naboulsi R, de Koning DJ, et al. 2023. Seasonal and age-related changes in sperm quality of farmed arctic charr (Salvelinus alpinus). BMC Genomics 24:519 [doi:10.1186/s12864-023-09614-9](https://doi.org/10.1186/s12864-023-09614-9) · [evidence](sample_qc/papers.md#prjna946925)
- **3 samples** · [PRJNA516628](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA516628)
  - Christensen KA, Rondeau EB, Minkley DR, Leong JS, et al. 2018. The Arctic charr (Salvelinus alpinus) genome and transcriptome assembly. PLoS ONE 13:e0204076 (retracted 2021, see P10) [doi:10.1371/journal.pone.0204076](https://doi.org/10.1371/journal.pone.0204076) · [evidence](sample_qc/papers.md#prjna516628)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8036](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8036) |
| Reference | fSalAlp3.hap1 · `GCA_054100595.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 169 sheet rows · 148 samples · 1443 contigs |
| Depth | Median and range across all 148 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

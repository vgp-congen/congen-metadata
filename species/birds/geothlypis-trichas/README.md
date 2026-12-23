<!-- congen:begin body -->
# *Geothlypis trichas* · Common yellowthroat

**Reference assembly**  [GCA_009764595.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009764595.1/) · **bGeoTri1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**25 wild samples** · **13.6×** median depth (8.0–39.0×) · **69,220,318** sites · **11** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **11 of 11** default samples. Larger symbols indicate more samples at a site. The PCA uses **12 fitted samples** and 28,422 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 (25%) separates the eastern birds, including the Wisconsin reference, from the western ones; the two Wyoming birds sit slightly toward the East. PC2 and PC3 each pick out one of the three eastern birds.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| East | Canada, USA | 3 | 2 | 2 |
| Unassigned | USA | 13 | 0 | 0 |
| West | Canada, USA | 9 | 9 | 9 |
| **Total** | | **25** | **11** | **11** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**12 of 25** pass sample QC. **11** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (13)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Common_yellowthroat_AZ_pool.bam](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Common_yellowthroat_FL_pool.bam](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Common_yellowthroat_NY_pool.bam](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Common_yellowthroat_WI_female_pool.bam](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Common_yellowthroat_WI_pool.bam](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NYHIBib](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NYHIMask](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NYLOBib](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NYLOMask](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WIHIBib](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WIHIMask](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WILOBib](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [WILOMask](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMN12631222](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 25 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **11 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/vcfs/raw.vcf.gz.tbi) | 13.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/callable_sites/callable_sites.bed) | 1.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/qc/plink_input.vcf.gz.csi) | 21.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 11
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **254.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1
sample=SAMN55383022
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009764595.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **13 samples** · [PRJNA734331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734331)
  - Sly ND, Freeman-Gallant CR, Henschen AE, Minias P, Whittingham LA, Dunn PO. 2022. Molecular parallelism in signaling function across different sexually selected ornaments in a warbler. Proceedings of the National Academy of Sciences USA 119(8): e2120482119 [doi:10.1073/pnas.2120482119](https://doi.org/10.1073/pnas.2120482119) · 8 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna734331-1)
  - Dunn PO, Sly ND, Freeman-Gallant CR, Henschen AE, Bossu CM, Ruegg KC, Minias P, Whittingham LA. 2024. Sexually selected differences in warbler plumage are related to a putative inversion on the Z chromosome. Molecular Ecology 33(21): e17525 [doi:10.1111/mec.17525](https://doi.org/10.1111/mec.17525) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna734331-2)
- **11 samples** · [PRJNA1424374](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1424374)
  - Zamudio-Beltrán LE, Bossu CM, Bueno-Hernández AA, Dunn PO, Sly ND, Rayne C, Anderson EC, Hernández-Baños BE, Ruegg KC. 2024. Parallel and convergent evolution in genes underlying seasonal migration. Evolution Letters 9(2): 189-208 [doi:10.1093/evlett/qrae064](https://doi.org/10.1093/evlett/qrae064) · [evidence](sample_qc/papers.md#prjna1424374)
- **1 sample** · [PRJNA1320661](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1320661)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1320661)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 135433](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=135433) |
| Reference | bGeoTri1.pri · `GCA_009764595.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 42 sheet rows · 25 samples · 278 contigs |
| Depth | Median and range across all 25 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->

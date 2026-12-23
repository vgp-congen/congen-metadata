<!-- congen:begin body -->
# *Takifugu rubripes* · Torafugu

**Reference assembly**  [GCA_901000725.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_901000725.3/) · **fTakRub1.3** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**62 samples** · **11.9×** median depth (8.2–54.0×) · **8,574,981** sites · **25** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC8](sample_qc/decisions.md#dec8) · Is the record prefecture and shared point (Japan:Fukui 35.74 N 136.02 E; Japan:Aichi 34.59 N 137.03 E) of the commercially wild-caught fish their biological provenance? *interim: yes at the prefecture and shared point, location_basis record, with location_notes that the point marks the source area (possibly a landing area) and not a capture site.* (20 samples)
> - [DEC14](sample_qc/decisions.md#dec14) · What is the sample type of the market-bought WT-Torafugu, WT-Torafugu-2 and WT-Torafugu-3, and so of the doubled haploids of WT-1? *interim: bred line (possible) for all five; the doubled haploids follow WT-1 and would be captive if WT-1 was wild-caught.* (5 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **25 of 25** default samples. Larger symbols indicate more samples at a site. The PCA uses **49 fitted samples** and 28,579 SNPs. The detailed report includes 12 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates every Japanese fish from every Chinese fish; Chinese fish spread by family on PC2 and PC3, and the Yellow Sea fish overlap some Tanghai cultured fish, the kin links behind their wild (possible) type. Hollow markers are projected relatives and doubled haploids.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| China | China (Yellow Sea), unknown | 36 | 6 | 6 |
| Japan | Japan, unknown | 26 | 19 | 19 |
| **Total** | | **62** | **25** | **25** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**61 of 62** pass sample QC. **25** enter the default cohort. 23 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (36)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [R01](sample_qc/README.md#choosing-samples) | China | sample type |
| [R03](sample_qc/README.md#choosing-samples) | China | sample type |
| [R04](sample_qc/README.md#choosing-samples) | China | sample type |
| [R07](sample_qc/README.md#choosing-samples) | China | sample type |
| [R08](sample_qc/decisions.md#dec21) | China | sample type |
| [R09](sample_qc/README.md#choosing-samples) | China | sample type |
| [R10](sample_qc/README.md#choosing-samples) | China | sample type |
| [R11](sample_qc/README.md#choosing-samples) | China | sample type |
| [R12](sample_qc/README.md#choosing-samples) | China | sample type |
| [R14](sample_qc/README.md#choosing-samples) | China | sample type |
| [R15](sample_qc/README.md#choosing-samples) | China | sample type |
| [R16](sample_qc/README.md#choosing-samples) | China | sample type |
| [R17](sample_qc/README.md#choosing-samples) | China | sample type |
| [R18](sample_qc/README.md#choosing-samples) | China | sample type |
| [R20](sample_qc/README.md#choosing-samples) | China | sample type |
| [R21](sample_qc/README.md#choosing-samples) | China | sample type |
| [R22](sample_qc/README.md#choosing-samples) | China | sample type |
| [R23](sample_qc/README.md#choosing-samples) | China | sample type |
| [R24](sample_qc/README.md#choosing-samples) | China | sample type |
| [R25](sample_qc/README.md#choosing-samples) | China | sample type |
| [R26](sample_qc/README.md#choosing-samples) | China | sample type |
| [R27](sample_qc/README.md#choosing-samples) | China | sample type |
| [R28](sample_qc/README.md#choosing-samples) | China | sample type |
| [R29](sample_qc/README.md#choosing-samples) | China | sample type |
| [R31](sample_qc/README.md#choosing-samples) | China | sample type |
| [R32](sample_qc/README.md#choosing-samples) | China | sample type |
| [Tr_10](sample_qc/README.md#choosing-samples) | China | relatedness |
| [Tr_6](sample_qc/README.md#choosing-samples) | China | relatedness |
| [Tr_7](sample_qc/README.md#choosing-samples) | China | relatedness |
| [Tr_9](sample_qc/README.md#choosing-samples) | China | relatedness |
| [DH-Torafugu](sample_qc/README.md#choosing-samples) | Japan | sample type |
| [DH-Torafugu-2](sample_qc/README.md#choosing-samples) | Japan | sample type |
| [Resequencing data of wild torafugu UT07](sample_qc/decisions.md#dec9) | Japan | QC failure |
| [WT-Torafugu](sample_qc/README.md#choosing-samples) | Japan | sample type |
| [WT-Torafugu-2](sample_qc/README.md#choosing-samples) | Japan | sample type |
| [WT-Torafugu-3](sample_qc/README.md#choosing-samples) | Japan | sample type |

</details>

**Excluded by design** · [SAMEA104384834](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 62 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **25 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz.tbi) | 3.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/callable_sites.bed) | 2.0 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/plink_input.vcf.gz.csi) | 39.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 25
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **26 samples** · [PRJNA522329](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA522329)
  - Zhang H, Hou J, Liu H, Zhu H, Xu G, Xu J (2020). Adaptive evolution of low-salinity tolerance and hypoosmotic regulation in a euryhaline teleost, Takifugu obscurus. Marine Biology 167:90 [doi:10.1007/s00227-020-03705-x](https://doi.org/10.1007/s00227-020-03705-x) · [evidence](sample_qc/papers.md#prjna522329)
- **19 samples** · [PRJDB7538](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7538)
  - Sato M, Hosoya S, Yoshikawa S, Ohki S, Kobayashi Y, Itou T, Kikuchi K (2019). A highly flexible and repeatable genotyping method for aquaculture studies based on target amplicon sequencing using next-generation sequencing technology. Scientific Reports 9:6904 [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x) · [evidence](sample_qc/papers.md#prjdb7538)
- **10 samples** · [PRJNA638440](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA638440)
  - Liu B, Zhou Z, Bai Y, Yang J, Shi Y, Pu F, Xu P (2021). Genome-scale phylogenetic and population genetic studies provide insight into introgression and adaptive evolution of Takifugu species in East Asia. Frontiers in Genetics 12:625600 [doi:10.3389/fgene.2021.625600](https://doi.org/10.3389/fgene.2021.625600) · [evidence](sample_qc/papers.md#prjna638440)
- **5 samples** · [PRJDB3068](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB3068)
  - Zhang H, Tan E, Suzuki Y, Hirose Y, Kinoshita S, Okano H, Kudoh J, Shimizu A, Saito K, Watabe S, Asakawa S (2014). Dramatic improvement in genome assembly achieved using doubled-haploid genomes. Scientific Reports 4:6780 [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780) · [evidence](sample_qc/papers.md#prjdb3068)
- **1 sample** · [PRJDB6607](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB6607)
  - Yoshitake K, Igarashi Y, Mizukoshi M, Kinoshita S, Mitsuyama S, Suzuki Y, Saito K, Watabe S, Asakawa S (2018). Artificially designed hybrids facilitate efficient generation of high-resolution linkage maps. Scientific Reports 8:16104 [doi:10.1038/s41598-018-34431-6](https://doi.org/10.1038/s41598-018-34431-6) · [evidence](sample_qc/papers.md#prjdb6607)
- **1 sample** · [PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb19273)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 31033](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=31033) |
| Reference | fTakRub1.3 · `GCA_901000725.3` · paired RefSeq `GCF_901000725.3` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 62 sheet rows · 62 samples · 128 contigs |
| Depth | Median and range across all 62 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
